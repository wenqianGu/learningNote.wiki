## Mongo shell
* 当database部署出去的时候，有可能没办法通过可视化工具直接连
* 需要通过命令行连接到虚拟机，然后再连接到数据库 
* Mongo shell里面的语言类似于js和nodeJS

### 场景的commond line
* show dbs ->当前开发环境下，有那些数据库 
* use school ->当前school （collection） 可能不存在，新建存入内存中；当插入数据之后，会存在硬盘上；
```mongosh
school> db.students.insertOne({name:"mason"})
{
  acknowledged: true,
  insertedId: ObjectId("6316dc56a0cb52b4eb88519c")
}

```
