1、默认值，此时 input 可修改
```
<input defaultValue="default text"/>
```
2、默认有值，且为只读， React 中，如果使用了 value 属性时，input 标签为只读
```
<input value="{this.state.text}"/>
```
3、若需要既有默认值，又希望能修改，则需要 input 的 onChange 事件
```
<input value="{this.state.text}" onChange={e => this.handleChange(e)}/>
```
onChange 事件可如下方式
```
handleChange(e) {
	this.setState({
		text: e.target.value
	})
}
```
4、表单中 input 比较多的情况下，可如下表示
```
<form onChange={e=>this.handleChange(e)}>
<input name="account"/>
<input name="password"/>
</form>
```
onChange 事件为
```
handleChange(e) {
	this.setState({
		[e.target.name]: e.target.value
	})
}
```