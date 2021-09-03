### client是如何获取配置更新的
client会使用一种长轮询方式 
**伪代码**
```
 while(true){
  response = longPull()
  if(response.success){
    changeThreadPoolProperty(response.config);
  }
}
```
### admin端是如何处理长轮询的
admin运用`DeferredResult`来处理长轮询的请求。我也没接触过这个。
会将这个请求给保存到一个map里面去

### admin在修改线程池参数
+ 修改时，会放置到redis中一个数据，保存修改的相关信息。
+ 在admin启动时，会启动一个定时任务，1s执行一次。检测redis是否存在数据变更这些key,如果存在，将返回修改的结果。并显示结果






