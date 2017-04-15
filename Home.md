# Welcome to the dvbseserviceview wiki!

Main features.

* View DVB service information acquired by [DVBStreamExplorer](http://www.dvbstreamexplorer.com/dvbse/dvbse.php) and exported to XML file.
* View DVB EIT (EPG) information acquired by [DVBStreamExplorer](http://www.dvbstreamexplorer.com/dvbse/dvbse.php) TS Monitor and exported to XML file.
* Compare DVB services scanned by [DVBStreamExplorer](http://www.dvbstreamexplorer.com/dvbse/dvbse.php) at different points in time.

![dvbseserviceview main view](wiki/images/serviceview.png)

Filter options for service view. Create a list og filter conditions for services to be either included or excluded in view. Multiple conditions of same attribute type are OR'ed. Conditions of different attribute types are AND'ed. In example below all services that include HbbTV feature will be included in service list. The 'features' attribute type is handled a bit special. To list all services with contains both mhp and hbbtv features create a feature filter with value 'mhp,hbbtv'. To list all services that contains at least either mhp or hbbtv feature create two feature filters with values 'mhp' and 'hbbtv'. 

![dvbseserviceview main view](wiki/images/filter-config.png)

Example below of EIT information from loaded file. This example shows events for Discovery Channel.

![dvbseserviceview main view](wiki/images/service-eit.png)

Comparing two DVB-S service files scanned at different points in time. In screenshot below is shown MUX differences. MUX'es only found in either of the input files and list of MUX'es common to both input files.

![dvbseserviceview main view](wiki/images/mux-diff.png)

Below is shown service differences. This includes list of services only found in either of the input files; List of services that are different from both input files; List of services that are the same from both input files.

![dvbseserviceview main view](wiki/images/service-diff.png)

There is the option to configure which service properties should be included in service comparison. So for instance, it's possible to list services that are only different with regards to CA System ID property.
It is possible to only compare services from MUX'es common to both input list. If option used services list in 'Only in ...' will only included services that were added or removed from a MUX. Otherwise services from MUX'es not even included in a list will also be included in 'Only in ...' list. Often when an entire MUX is not included it's often a question about a bad day where there was a failure to tune. It might be desirable to exclude services from such MUX'es from comparison.
Service comparison settings shown below.

![dvbseserviceview main view](wiki/images/diff-settings.png)