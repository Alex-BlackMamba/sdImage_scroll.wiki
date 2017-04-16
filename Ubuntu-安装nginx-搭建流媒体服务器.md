1. wget http://nginx.org/download/nginx-1.9.9.tar.gz
2. git clone https://github.com/arut/nginx-rtmp-module.git

3. ./configure --with-http_ssl_module --add-module=../nginx-rtmp-module
4. make
5. sudo make install

步骤三会出错：
./configure: error: the HTTP rewrite module requires the PCRE library.
You can either disable the module by using --without-http_rewrite_module
option, or install the PCRE library into the system, or build the PCRE library
statically from the source with nginx by using --with-pcre=<path> option.


所需要做的是，安装pcre依赖库：
sudo apt-get update 
sudo apt-get install libpcre3 libpcre3-dev 

你可能还需要安装
sudo apt-get install openssl libssl-dev

启动：
安装完毕后用/usr/local/nigix/sbin/
启动nginx     #sudo ./nginx 

最后访问：
http://9.191.92.179/