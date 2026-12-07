# 江苏省长江崩岸预警应用系统前端代码
本仓库为崩岸系统前端代码，时间为2025-07-01，不是最新在部署运行中的版本。主要是更改了用于显示光纤数据的时间轴数据：
```js
// 生成最近 count 天的日期（含今日），按从早到晚排列，格式：2024-05-14
const getRecentDates = (count = 19) => {
    const today = dayjs().startOf('day')
    return Array.from({ length: count }, (_, i) =>
        today.subtract(count - 1 - i, 'day').format('YYYY-MM-DD'),
    )
}
```
> [dataChartSetting.js](src/components/bankTwin/dataChartSettings.js) 里有使用到该函数

将原本手动硬编码的时间轴改为了动态获取当前日期。

2026年12月7日更新。

