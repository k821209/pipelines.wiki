```javascript

# class 안쪽

const upLabel = ['Floating']
const downLabel = ['Drowning']
# ... 을 써주면 계층하나가 풀리는 기능
# [1,2,3,4,...[5,6,7]] -> [1,2,3,4,5,6,7] 
var upData = upLabel.concat([Math.min(...upExpArray), this.quantile(upExpArray, 0.25), this.quantile(upExpArray, 0.75), Math.max(...upExpArray)])
upData = upData.concat(['color:green']) 
var downData = downLabel.concat([Math.min(...dwExpArray), this.quantile(dwExpArray, 0.25), this.quantile(dwExpArray, 0.75), Math.max(...dwExpArray)])
downData = downData.concat(['color:blue'])

# render part 
<Chart
	width={'100%'}
	height={350}
	chartType="CandlestickChart"
	loader={<div>Loading Chart</div>}
	data={[
		['phase', 'a', 'b', 'c', 'd', { role: "style" }],  # role : style 이라고 해줘야 해당 columns 이 스타일 용이라는 것을 인식함 
		downData,
		upData,
	]}
	options={{
		title: "Box plot of gene expression",
		bar: { groupWidth: '60%' },
		legend: 'none',
		seriesType: 'candlesticks',
		vAxis: { title: 'TPM', titleTextStyle: { italic: false } },
	}}
	rootProps={{ 'data-testid': '1' }}
/>
```

