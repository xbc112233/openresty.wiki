### 1 支持resueport后的代码逻辑
#### 1.1 "ngx\_event\_process\_init函数里，如果标记了reuseport，则不会进入ngx\_get\_connection，free\_connection\_n变量永远是很大的值，所以后面再ngx\_event\_accept中，ngx\_accept\_disabled永远是可用的（0）"

#### 1.2 ngx\_clone\_listening 里面，如果当前是resueport模式，则按照监听的端口和worker进程数量，依次复制socket fd

	ngx_int_t
	ngx_clone_listening(ngx_conf_t *cf, ngx_listening_t *ls)
	{

		#if (NGX_HAVE_REUSEPORT)
	
	    ngx_int_t         n;
	    ngx_core_conf_t  *ccf;
	    ngx_listening_t   ols;
	
	    if (!ls->reuseport) {
	        return NGX_OK;
	    }
	
	    ols = *ls;
	
	    ccf = (ngx_core_conf_t *) ngx_get_conf(cf->cycle->conf_ctx,
	                                           ngx_core_module);
	
	    for (n = 1; n < ccf->worker_processes; n++) {
	
	        /* create a socket for each worker process */
	
	        ls = ngx_array_push(&cf->cycle->listening);
	        if (ls == NULL) {
	            return NGX_ERROR;
	        }
	
	        *ls = ols;
	        ls->worker = n;
	    }
		#endif
	    return NGX_OK;
	}

### 2. ngxin初始化http、rtmp套接字
	根据配置的http和rtmp端口，创建好listen结构体信息，最后统一到ngx_open_listening_sockets绑定，
      监听，这些都是在父进程里进行的

### 3. epoll初始化相关
	nginx先按照读取的配置，初始化http和rtmp的监听端口套接字。在fork了worker进程以后，
        再初始化epoll模块，然后将已经监听起来的套接字加入epoll全局句柄ep
       （每一个工作进程一个）。fork出子进程后，每个子进程都有一个全局的epoll句柄ep，
        所有事件都注册到这个ep上

### 4. 模块加载
	1. 启动时候加载顺序应该是按照CORE_MODULES配置，生成到ngx_modules数组里依次加载，
	2. main函数里面，先执行ngx_init_cycle，listen所有模块的套接字，ngx_conf_handler里，
           执行ngx_command_t 里的set函数， 如ngx_http_block和ngx_rtmp_block，block函数
           里面有各个模块的postconfiguration；
	3. ngx_spawn_process里调用fork出worker进程的时候，
	   ngx_worker_process_cycle（unix版本）里的
	   ngx_worker_process_init 调用每个模块的init_process，这个里面初始化epoll

### 5. 模块执行顺序
    首先是nginx给lua发HTTP的connect和PLAY消息，走到notify模块，然后发RTMP流，走到rtmp_cmd模块

### 6. 关于ngx_buf_t结构体里的start,pos,last,end
    最近定位了一个bug，代码模型如下：
    初始化：
    tctx->carg[4096];
    tctx->barg.start = tctx->barg.pos = tctx->barg.last = tctx->carg;
    tctx->barg.end = tctx->carg + sizeof(tctx->carg);
    。。。。
    barg是一个buf，把他和carg这一个char数组关联起来
    使用：
    tctx->barg.last = tctx->barg.pos;                //此处bug，没有把pos置回carg的首地址
    tctx->barg.last = ngx_snprintf(tctx->barg.last, 
        tctx->barg.end - tctx->barg.last, "Begin=%T", 
        tctx->begin);
    问题就在注释处，因为没有把pos置回carg的首地址，所以在netcall模块发包后，pos每次向前移动
    16字节（业务逻辑，定长的16），导致carg数组不停的追加"Begin=XX"的16字节字符串，所以每次
    运行42分25秒左右，业务中断，因为每16字节的自加，把carg的4096个空间填满了
    ps：buf结构体里面,start和end应该是不变的，表示这个buf的定长大小，但pos和last是动态的，
    比如openresty里，每次到发送模块的时候，pos会往前递增发送的大小n，而业务层每次填包n字节，
    会让last往后移动n
    
