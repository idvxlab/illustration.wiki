# 用户行为 Json 定义
## 结构
```json
{
  "taxonomy": "",
  "type": "",
  "parameters": {}
}
```

## 实例
### 画布级别
```json
{
  "taxonomy": "canvas",
  "type": "add",
  "parameters": {}
}
```
type 有两种 add 或者 delete
- [ ] Q1 这里是否需要添加元素的信息，例如 id type name 这些如果素材上有的，可以直接带过来，如果素材上没有的话就是默认的一些名字，其实没有什么表意
- [ ] Q2 type 之前只写了 add delete 这里是否需要 rename