## D3 - Barchart

Om een barchart te maken ben ik als eerst begonnen met het volgen van een tutorial van Curran Kelleher. A.d.h.v. de tutorial was het me gelukt om een statische barchart te maken met wat dummy data. Vervolgens ben ik eigen data gaan inladen. De gekozen data is een crypto dataset van de coin Cardano. Hierin gebruik ik de closing rate van Cardano op een gegeven dag.

```js
function render(data) {
	// Dimensions
	const margin = { top: 20, right: 20, bottom: 20, left: 20 };
	const innerWidth = width - margin.left - margin.right;
	const innerHeight = height - margin.top - margin.bottom;

	// Data
	const xValue = (d) => d.price;
	const yValue = (d) => d.date;

	// Bar rectangles
	const xScale = scaleLinear()
		.domain([0, max(data, xValue)])
		.range([0, innerWidth]);
	const yScale = scaleBand()
		.domain(data.map(yValue))
		.range([0, innerHeight])
		.padding(0.1);

	// SVG Element in variable g
	const g = svg
		.append('g')
		.attr('transform', `translate(${margin.left}, ${margin.top})`);

	// X & Y Axis
	g.append('g').call(axisLeft(yScale));
	g.append('g')
		.call(axisBottom(xScale))
		.attr('transform', `translate(0, ${innerHeight})`);

	// Draw chart based on data
	g.selectAll('rect')
		.data(data)
		.enter(data)
		.append('rect')
		.attr('y', (d) => yScale(yValue(d)))
		.attr('width', (d) => xScale(xValue(d)))
		.attr('height', yScale.bandwidth())
		.attr('fill', 'steelblue');
}
```

De data wordt opgehaald met de volgende functie:

```js
function createChart(path) {
	return csv(path)
		.then((data) => {
			const newData = data.map((data) => ({
				date: new Date(data.Date).getFullYear(),
				price: parseFloat(data.Close),
			}));
			return newData;
		})
		.then((newData) => render(newData));
}
```

Nadat ik de barchart had gemaakt en eigen data kon inladen ben ik aan de slag gegaan met het opmaken van de barchart. De barchart heb ik een titel gegeven en een labels voor de x axis. Daarnaast heb ik de ticks op de x as aangepast zodat het een roster creëert.

```js
x.append('text')
    .attr('y', 50)
    .attr('x', innerWidth / 2 - 20)
    .attr('fill', 'black')
    .text('Price per Coin')
    .style('font-size', '14px')
    .style('font-family', 'sans-serif');

y.append('text')
    .attr('class', 'title')
    .attr('y', -35)
    .attr('text-anchor', 'start')
    .attr('fill', 'black')
    .text('Coin currency price trend last 5 years')
    .style('font-size', '14px')
    .style('font-family', 'sans-serif');

const x = chart
    .append('g')
    .attr('class', 'x-axis')
    .attr('transform', `translate(0, ${innerHeight})`);

x.call(xAxis.tickFormat(formatNumber).tickSize(-innerHeight))
``` 

Uiteindelijke resultaat:

<img width="774" alt="result" src="https://user-images.githubusercontent.com/43675725/142421777-e1df66bf-2c62-4150-9a41-b42a49354c33.png">