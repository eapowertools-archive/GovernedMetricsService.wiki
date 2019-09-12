## EA Powertools Governed Metrics Service documentation

Qlik Sense enables self-service visualization with a balance of control and agility that gives IT confidence that the visualizations that users are empowered to create are correct.  One way this is enabled is through the use of ![masteritems.png](https://github.com/eapowertools/GovernedMetricsService/blob/master/img/masteritems.png) Master Items.  A Master Item is a dimension or measure that is defined by a central IT or BI team or line of business analyst and deployed to users in conjunction with a Qlik Sense application.
 
This capability enables users to create visualizations with trusted dimensions and measures without having to author or understand the underlying business logic.  This is an important requirement of modern self-service analytics platforms.
 
The Qlik Governed Metrics Service (GMS) Power Tool builds upon this capability by allowing metrics that are defined externally to Qlik Sense to be loaded and applied to one or more applications. The metrics that are loaded to each application are configurable and managed through the Qlik Management Console via custom properties.

## How does it work?

GMS loads externally defined metrics and applies them to one or more designated applications. Complete with an installation and test page, GMS will quickly have you on the right track to governed self-service. 

GMS is a REST api + node.js-based module using the Qlik EA Powertools Service Dispatcher framework.

[comment]: <> (![EA Power Tools](https://github.com/eapowertools/GovernedMetricsService/wiki/imgs/PowerToolsLogoNew.png "EA Power Tools") 

<div style="overflow-x:auto;">
<table style="border: none;">
<tr>
<td style="border: none;">
<img src="https://github.com/eapowertools/GovernedMetricsService/blob/master/img/workflow.png">
</td>
<td style="border: none;">
<ul>
<li>Metrics defined in an external database or XLS.</li>
<li>Metrics extracted into a Metrics Library QVF application.</li>
<li>GMS Power Tool reads the Metrics Library QVF and applies metrics to one or more applications.</li>
</ul>
</td>
</table>
</div>