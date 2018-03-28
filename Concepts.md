# Options
Options of charts inherit from base option:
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

Please check charts' exclusive options in VizArt modules' pages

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

## Three steps to use a chart
1. initialize a chart with domId and declarative options
```
const opt = {
  ...
};
const chart = chord('#chart', opt)
```
You only need to provide essential options. [Demo](https://vizartjs.github.io/demo.html) is a good place to check essential options for all charts. You may check up Documentation of each component for full option spec so as to control more chart behaviours.

2. Render a chart with data
```
chart.render(data) // this should be called only once
```
3. Change a chart on the fly (with options in a minimum)
```
// copy and update full options
const opt = chart.options();
opt.plots.opacityArea = o.4

// or in minimum
const opt = { plots: {opacityArea: 0.2 }};

// update options and redraw chart
chart.options(opt);
chart.update();

```
