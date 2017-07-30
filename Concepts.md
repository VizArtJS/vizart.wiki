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