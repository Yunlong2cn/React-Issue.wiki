1、默认值
```
<select defaultValue="3">
	<option value="1">选项一</option>
	<option value="2">选项二</option>
	<option value="3">选项三</option>
	<option value="4">选项四</option>
	<option value="5">选项五</option>
</select>
```
2、通过 state 设置 select 的默认值
```
<select defaultValue={this.state.selected}>
	<option value="1">选项一</option>
	<option value="2">选项二</option>
	<option value="3">选项三</option>
	<option value="4">选项四</option>
	<option value="5">选项五</option>
</select>
```
3、select 支持 onChange 事件
```
<select defaultValue={this.state.selected} onChange={e=>this.handleSelected(e)}>
	<option value="1">选项一</option>
	<option value="2">选项二</option>
	<option value="3">选项三</option>
	<option value="4">选项四</option>
	<option value="5">选项五</option>
</select>
```

值得注意的是，当 select 使用 value 属性时，配合 onChange 事件虽然可以更新状态，但是其渲染效果不变，因此这里不推荐使用 value 属性，而是如上过程中使用 defaultValue 属性代替（这个地方是测试过后的结果，如有不对或理解偏差，请指正）