### 编辑状态
如果想要`tableView`可编辑，则要实现如下代理，返回值为`YES`
```objc
- (BOOL)tableView:(UITableView *)tableView canEditRowAtIndexPath:(NSIndexPath *)indexPath {
    return YES;
}
```

如果想要`tableView`可移动，则要实现如下代理
```objc
- (BOOL)tableView:(UITableView *)tableView canMoveRowAtIndexPath:(NSIndexPath *)indexPath {
     return YES;
}

- (void)tableView:(UITableView *)tableView moveRowAtIndexPath:(NSIndexPath *)sourceIndexPath toIndexPath:(NSIndexPath *)destinationIndexPath {
    
}
```

### 常见tableView崩溃问题
1. Invalid update: invalid number of rows in section 0.  
在编辑时（添加，删除...），必须先更新数据源，不然就会报无效的行