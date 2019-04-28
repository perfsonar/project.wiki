## End user documentation

The results of the experimentation of running perfSONAR on low cost hardware along with our current recommendations is [documented on our docs website.](http://docs.perfsonar.net/install_small_node_details.html).

Below is information that predates the redaction of the above documentation.  It is kept for historical reasons only.


***

### Exploration

> Here is a summary of various projects exploring the use of perfSONAR on low-cost hardware.

| **Who**  | **Hardware** | **Project URLs** | **Summary of results so far** |
|:---------|:-------------|:-----------------|:------------------------------|
| ESnet (Brian Tierney and Nick Buraglio) | [Cubox-i Pro](http://www.solid-run.com/products/cubox-i-mini-computer/cubox-i-specifications/) | [images and rpms](http://downloads.es.net/pub/perfsonar/cubox/), [install notes](http://goo.gl/eNsDQA,) | works with both Fedora and Debian, max TCP bw is 350 Mbps |
| Univ Hawaii (Alan Whinery) | Raspberry PI,  [BeagleBone Black](http://beagleboard.org/black), Cubox| coming soon      | coming soon                   |
| RNP (Murlio Vetter)| Raspberry PI , Cubox, [Blue Appliance 847 ](http://engemicro.com.br/mini-pc-blue-appliance-847-wifi-intel-dual-core-2gb-ddr3-hd-320-sata-2-gigabit-lan-2-videos-1-serial-4460.html) | [Cubox Install Guide](https://wiki.rnp.br/pages/viewpage.action?pageId=73632000), [Raspberry PI Install Guide](https://wiki.rnp.br/pages/viewpage.action?pageId=71525562), [Blue Appliance 847 Install Guide](https://wiki.rnp.br/pages/viewpage.action?pageId=78643344) | see below                     |
| LSU (Jeffry Handal ) | [BeagleBone Black](http://beagleboard.org/black) | coming soon      | coming soon                   |
| Nasa Ames (Mark Foster) | [MiraBox](https://www.globalscaletechnologies.com/p-58-mirabox-development-kit.aspx) | coming soon      | coming soon                   |
| KanREN (Casey Russell/Cort Buffington) | Cubox-i      |  coming soon     | coming soon                   |
| Univ Arkansas (Rick McMullen)| Cubox 4i, ARM 7 |  coming soon     | coming soon                   |
| AARnet (Alex Dodson)| [banana PI](http://lemaker.org/) |  coming soon     | coming soon                   |



---


Useful Links:

  * [email thread on perfSONAR user list](https://lists.internet2.edu/sympa/arc/perfsonar-user/2014-05/msg00004.html)
  * [Little Boxes In The Internet Monitoring Biz](http://perfclub.org/?p=69)
  * [Cubox Wiki](http://www.solid-run.com/wiki/Main_Page)
  * [Cubox Linux user forum](http://www.solid-run.com/community/linux-on-cubox-i-and-hummingboard-f8.html)

RNP Summary:

  * [Terena Article](https://tnc2014.terena.org/getfile/1050)
  * Rapsberry PI Works fine with Adafruit Ultimate GPS, for OWD tests.
  * Cubox  throughput ~600 Mbps.
  * Blue Appliance 847 works fine with Garmin GPS 18x LVC, for OWD and Bandwidth tests simultaneously on separated NIC interfaces.  Throughput ~900 Mbps.