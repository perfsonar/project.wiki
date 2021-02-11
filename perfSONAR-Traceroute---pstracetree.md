# Review of the [perfSONAR](http://www.perfsonar.net) traceroute proof of concept (October 2018 - January 2019) – pstracetree 

## Objective

To review the existing code and provide an opinion as to whether it could be expanded and used within the [perfSONAR](http://www.perfsonar.net) framework.

To investigate potential different traceroute options that could be incorporated into the [perfSONAR](http://www.perfsonar.net) framework.


## pstracetree

The ideal for pstracetree was to provide a visual representation traceroute using data from the [perfSONAR](http://www.perfsonar.net) Measurement Archive. It would provide an ‘A-Z’ visual routemap, giving optional relevant information from each node in the traceroute, and the connections between each node.

pstracetree is written predominately in HTML(4) and JavaScript. It makes use of the jQuery framework, some ajax, along with a visualisation package from highcharts.com, who are based in Norway. 

As with many HTML / JavaScript applications, it is easy to just ‘lump’ everything into one large class, with little structure, and sadly, that is what has happened with pstracetree. This leads to inefficient maintenance (apart from somebody who ‘lives’ in the package) and limited reuse of code.

The coding comments within pstracetree are minimal, making it harder to follow and understand the existing code. By definition of the purpose of this application, the code contains a lot of Math, again rarely commented on how it works, so would take some time to completely understand and maintain it.

The current API interface with existing [perfSONAR](http://www.perfsonar.net) is not there. The way data is retrieved doesn’t seem to fit into the same API pattern that I am aware of to retrieve such data, so if this was to be used, further development would also be required around this aspect.

In my attempts to run the application, although I have had some success, I feel I haven’t seen its full functionality, but from what I have seen (sample graphical nodes linked together) I really feel this is far from ‘production’ ready by a long way, and to understand the code, and get it working to its full capacity, and interfacing into the existing [perfSONAR](http://www.perfsonar.net) framework, I think may be time better spent in other ways.


## Other Options.

Looking at other options that might be available, and trying to stay within the same software stack we already have, I initially looked at an offering using Grafana – the only one I could find was the [Tracerouter Map Panel]( https://grafana.com/grafana/plugins/gowee-traceroutemap-panel), which initially looked OK, but after discussion with team members at our weekly stand-up, it seems that it would not fit our requirements.

There are many companies that do provide traceroute solutions, usually paid, for example [Solarwinds](https://www.solarwinds.com/engineers-toolset/use-cases/traceroute), [gsuite]( https://gsuite.tools/traceroute), [dotcom]( https://www.dotcom-monitor.com/wiki/knowledge-base/visual-traceroute-graphical-tool/) and[ visualtraceroute]( https://visualtraceroute.net/). There is even a wiki page dedicated to traceroute ‘like’ tools within our own [GEANT pages](https://wiki.geant.org/display/public/EK/Traceroute+LikeTools).

## Conclusion

I feel it would be better to restart the project either using a new third party API provider or writing it from scratch using our existing toolset and software stack. The option to rewrite it would allow us to define the functionality we require along with all API calls to our dataset. If we were to use a third-party package, we would most likely have to pay for this customisation, on top of the base package.

