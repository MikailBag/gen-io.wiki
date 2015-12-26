Example for redis:
```javascript
let genio=require('gen-io');
let nodeRedis=require('redis');
let asyncClient=nodeRedis.createClient();
genio(function*(){
    let client=new Context(asyncClient);
    yield client.set('hello','world')



})



```