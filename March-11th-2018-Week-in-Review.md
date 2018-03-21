# March 11th 2018 Week in Review

This is a first of our series of posts that will happen weekly or bi-weekly. It will start with a basic format and grow from there. So if your new and just following then hopefully some of the information included can help you get caught up to where the community is tracking today. 

If your looking to kick the tires and try things out with the current code base you can get it integrated and running with OpenStack Zun which is the OpenStack Container Service. Read through the public post to get this working with DevStack today [here](https://gist.github.com/eadamsintel/86bd12acd7052ea061766f9698f69819). 

### Notable Pull Request Information:    
* It's happened the initial import of virtcontainers to Kata Containers runtime. It is a Go library designed to manage hardware virtualized pods and containers. It is the core Clear Containers framework and will become the core Kata Containers framework today. Efforts ongoing cleaning things up.  
* After the import the initial runtime CLI implementation was added.
* Early start to the kata API is ongoing and has been extended to include K8s pods, Storage, Network, plugins, VM templates, and proxy.
* With the initial import of virtcontainers runtime into Kata Containers runtime we now have the beginnings of a plugin for hypervisor which will add the ability to communicate with qemu initially.

### Getting in touch with the community:
We would love to see you get involved. Come and speak to us. We have several ways that you can connect to us from IRC, Slack, mailing list, etc. the links to each are below.

[Mailing List](http://lists.katacontainers.io/)  
Freednode IRC [#kata-dev](http://webchat.freenode.net/?channels=kata-dev) [#kata-general](http://webchat.freenode.net/?channels=kata-general)  
Slack [Channel](https://katacontainers.slack.com/) or [invite](http://bit.ly/KataSlack)  
[Facebook](https://www.facebook.com/KataContainers)  
[Twitter](https://twitter.com/KataContainers)  

### How to get involved:  
https://github.com/kata-containers/community/blob/master/CONTRIBUTING.md  

### Meeting Discussion March 12th
* Discussed virtcontainers proposed API extensions since the initial merge

### Meeting Schedules  

| Working Committee Schedule | Architecture Committee Schedule |  
|:-------------------------------------------------:|:-----------------------------------------------:|  
| Dial-In: https://zoom.us/j/828948400 | Dial-in: https://zoom.us/j/684258711 |  
| (Bi-Weekly Thursday Meetings) | (Bi-Weekly Monday Meetings) |  
| | |  
| Meetings held at 8:00am PST | Meetings held at 8:00am PST |  
| April 5 | April 2 |  
| May 3 | April 30 |  
| | |  
| Meetings held at 5:00pm PST | Meetings held at 5:00pm PST |  
| March 22 | March 19 |  
| April 19 | April 16 |  
| May 17 | May 14 |  

If you would like to help contribute to this blog series you may send an email to the [kata mailing list](http://lists.katacontainers.io/cgi-bin/mailman/listinfo).  

