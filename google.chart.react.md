```javascript
<Chart
                                    width={'100%'}
                                    height={350}
                                    chartType="CandlestickChart"
                                    loader={<div>Loading Chart</div>}
                                    data={[
                                        ['phase', 'a', 'b', 'c', 'd', { role: "style" }],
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