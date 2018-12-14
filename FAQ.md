## 获取组件内的el-table实例

```vue
    <el-data-table
        ref="dataTable"
        v-bind="tableConfig"
    ></el-data-table>
```

```js
this.$refs.dataTable.$refs.table
```

## 手动调用el-data-table刷新

```js
this.$refs.dataTable.getList()
```

## 查询后刷新

### 场景
![](https://cdn-pri.nlark.com/yuque/0/2018/png/160590/1543571549979-6e8e9121-538d-47f6-a319-3f3941d2f3e0.png)