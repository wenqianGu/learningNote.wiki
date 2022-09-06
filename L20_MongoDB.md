## Mongo shell
* 当database部署出去的时候，有可能没办法通过可视化工具直接连
* 需要通过命令行连接到虚拟机，然后再连接到数据库 
* Mongo shell里面的语言类似于js和nodeJS
* cls ->删除之前的内容 

### 场景的commond line
* show dbs ->当前开发环境下，有那些数据库 
* use school ->当前school （collection） 可能不存在，新建存入内存中；当插入数据之后，会存在硬盘上；
```mongosh
school> db.students.insertOne({name:"mason"})
{
  acknowledged: true,
  insertedId: ObjectId("6316dc56a0cb52b4eb88519c")
}

school> db.students.insertOne({_id:"6316dca0cb52b4eb88519c",name:"mason"}
...
...
... )
{ acknowledged: true, insertedId: '6316dca0cb52b4eb88519c' }
school>

school> db.students.find()
[
  { _id: ObjectId("6316dc56a0cb52b4eb88519c"), name: 'mason' },
  { _id: '6316dca0cb52b4eb88519c', name: 'mason' }
]
school>

```
* find
 - db.students.find()
* show collections 
* ObjectId是不一样的数据类型
* 数据更新 
```mongosh
school> db.students.updateOne({name:"mason"},{$set:{name:"james"}})
{
  acknowledged: true,
  insertedId: null,
  matchedCount: 1,
  modifiedCount: 1,
  upsertedCount: 0
}

school> db.students.updateOne({name:"jason"},{$set:{age:20}})
school> db.students.updateOne({name:"jasme"},{$set:{age:31}},{upsert:true})
```
- updateOne 可以更新已经有的字段{name:"james"}，也可以增加新的字段{age:20} 
- updateOne第三个参数，可选项，options {upsert:true} ->当选择更新的项目没找到的时候，可以选择添加 
- updateMany ->找出所有符合条件的，做更新 

* delete 
 - deleteOne
 - deleteMany 
