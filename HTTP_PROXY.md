## HTTP_PROXY

### RUBY GEM

```cmd
gem sources --add http://rubygems.org/ --http-proxy http://user:pwd@server:port
gem install sass --http-proxy http://user:pwd@server:port
```
### npm 

```cmd
npm config set proxy http://user:pwd@server:port
npm config set https-proxy http://user:pwd@server:port
```

### Windows 32 代理下装 node-sass

node install node-sass 永远报一个 无法下载 github.xx.xx.node 

建议你设置 EXPORT HTTP_PROXY = proxy

WINDOWS 下的正确打开方式应该是

```cmd
set HTTP_PROXY = http://user:pwd@server:port

npm install node-sass
```
居然就成了
