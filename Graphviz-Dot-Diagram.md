
```
digraph G {

  subgraph cluster_client {
    style=filled;
    color=lightgrey;
    node [style=filled,color=white];
    discoverclient -> catalogclient -> mediaclient;
    label = "Client";
  }

  subgraph cluster_server {
    style=filled;
    color=lightgrey;
    node [style=filled,color=white];
    edge [style=hidden];
    discoverserver -> catalogserver -> mediaserver;
    label = "Server";
  }


  subgraph cluster_external {
    #style=filled;
    #color=lightgrey;
    #node [style=filled,color=white];
    #edge [style=hidden];
    timer;
    socket -> interfaces -> interface;
    label = "External";
  }

  discoverclient -> socket [label=discover];
  discoverserver -> socket [label=announce];
  discoveragent -> proxies [label=addproxy];
  discoveragent -> socket [label=callback];
  discoveragent -> socket [label=distribute];
  discoveragent -> timer [label=remind];
  discoveragent -> ssdpprotocol [label=format];

  proxies -> proxy [label=create];
  proxy -> listener [label=create];
  proxies -> proxyadder [label=callback];
  
  catalogclient -> listener [label=getcatalog];
  listener -> catalogsession [label=create];
  catalogsession -> catalogserver [label=getcatalog];
  catalogsession -> catalogfilter [label=findmediaserver];
  catalogfilter -> proxyadder [label=add];

  mediaclient -> listener [label=getmedia];
  listener -> mediasession [label=create];
  mediasession -> mediaserver [label=getmedia];
  mediasession -> mediafilter [label=passtrough];
  
}
```
