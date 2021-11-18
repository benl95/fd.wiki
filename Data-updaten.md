Nadat ik een statische barchart had gemaakt en vervolgens mijn eigen dataset had ingeladen, ben ik aan de slag gegaan met de update function.
Het updaten van de barchart ging nogal moeilijk, omdat x en y assen telkens helemaal opnieuw gerenderd werdt als ik een nieuwe dataset inlaadde. Dit kwam omdat de volgende logica in de `drawChart()` function stond. 

```js
// X & Y Axis
g.append('g').call(axisLeft(yScale));
g.append('g')
	.call(axisBottom(xScale))
	.attr('transform', `translate(0, ${innerHeight})`);
``` 

Telkens als de drawChart() function aangeroepen werd bij het inladen van een nieuwe dataset werd er een nieuwe x en y as geappend aan de SVG. Dit zorgde ervoor dat er meerdere x en y assen zaten op de barchart. Om deze bug te verhelpen heb ik de append method weggehaald en wordt alleen de `.call` method aangeroepen als de drawChart() function wordt aangeroepen. Dit zorgt ervoor dat als er nieuwe data wordt ingeladen de  bestaande x en y assen worden aangepast a.d.h.v de data. De uiteindelijke drawChart() function zag er als volgt uit. 

```js
export function drawChart(data) {
    const xValue = (d) => d.price;
    const yValue = (d) => d.date;
    const t = transition().duration(1000);

    xScale.domain([0, max(data, xValue)]);
    yScale.domain(data.map(yValue));

    const bars = chart.selectAll('rect').data(data);

    bars.join(
        (enter) =>
            enter
                .append('rect')
                .attr('y', (d) => yScale(yValue(d)))
                .attr('width', (d) => xScale(xValue(d)))
                .attr('height', yScale.bandwidth())
                .attr('fill', 'steelblue'),
        (update) =>
            update
                .transition(t)
                .attr('y', (d) => yScale(yValue(d)))
                .attr('width', (d) => xScale(xValue(d)))
    );

    x.call(xAxis.tickFormat(formatNumber).tickSize(-innerHeight))
        .select('.domain')
        .remove();

    y.call(yAxis).selectAll('.domain, .tick line').remove();
}
```