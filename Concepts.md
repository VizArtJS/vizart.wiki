# Options
Base options that are applied to all chart data:
```
{
    // v1.0
    chart: {
        type: null,
        width: null,
        height:null,
        className: null,
        margin: {
            left: 20,
            right: 20,
            top: 20,
            bottom: 20
        },
        background: {
            color: null,
            opacity: 1
        },
    },
    animation:  {
        enabled: true,
        duration: {
            add: 500,
            update: 1000,
            remove: 500,
            color: 500,
            quickUpdate: 500,
        } ,
    },
    events: {
        render: null,
        update: null,
        drilldown: null,
        drillup: null,
        drillupall: null,
        selection: null,
    },
    color: {
        schema : '',
        type: '', 
        kmeans: true, 
    },
    plots: {
        // chart's exclusive options
    },
    tooltip: {
        className: null,
        enabled: true,
        duration: 500,
        formatter:  ()=> { }
    },
    data: null,

}
```

Please check charts' exclusive options in pages of VizArt modules

# API

## Constructor
initialize a chart with domId and declarative options
```
let _opt = {
  ...
};
const _chart = new Chord('#chart', _opt)
```
You only need to provide essential options. [Demo](https://vizartjs.github.io/demo.html) is a good place to check essential options for all charts. You may check up Documentation of each component for full option spec so as to control more chart behaviours.

## render(data).
 Render a chart with data,  this should be called only once
```
_chart.render(data)
```
## update()
changes a chart on the fly
```
let _opt = _chart.options();
_opt.plots.opacityArea = o.4
_chart.options(_opt);

_chart.update();
```

