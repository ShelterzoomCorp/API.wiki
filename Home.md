Welcome to the API wiki!

There are three ways to integrate a Widget into your Website. 

1) Usual way: if properties is already added to ShelterZoom Database. Add on __each property page__ the following:
<ul>
<li>Button `<div>` with correlating 'propertyId'  `<div class="SHZOfferButton" propertyId="$propertyID"></div>`</li>
<li>Widget `<div>` with your SourceSystemID `<div id="SHZContainer" data-source="$sourceSystemID"></div>`.
This `<div>` need to be added somewhere at the end of the page (footer, etc.) because the widget intended view is in the right bottom corner of the page</li>
<li>Add a bundle code: `<script src="https://shelterzoom.firebaseapp.com/assets/main.bundle.js" charset="UTF-8" async="true" defer="true"></script>`</li>
</ul>

2) Manually: if there is no way to add properties to ShelterZoom Database. Add on __each property page__ the following (property will be automatically created in DB from button attributes)
<ul>
<li>Button `<div> with correlating 'propertyId'`
```html
    <div class="SHZOfferButton"
    propertyId="$propertyID" // mandatory
    propertyAddress="$propertyAddress" // mandatory
    propertyPhoto="$propertyPhoto"
    agentName="$AgentName"
    agentPhone="$agentPhone"
    agentEmail="$agentEmail"></div>
```
<li>
<li>Widget `<div>` with your SourceSystemID `<div id="SHZContainer" data-source="$sourceSystemID"></div>`
This `<div>` need to be added somewhere at the end of the page (footer, etc.)</li>
<li>Add a bundle code: `<script src="https://shelterzoom.firebaseapp.com/assets/main.bundle.js" charset="UTF-8" async="true" defer="true"></script>`</li>
</ul>

3) If there is no way to add properties to ShelterZoom Database as well as there is no way to add “offerButton” on the property page, then add a button with the following attributes to any page of website (e.g.Home page). After clicking on it the new popup window will be opened with an empty offer form. A new property will be created in DB after filling the form.
<ul>
<li>Button `<div>` without 'propertyId'. Your SourceSystemID must be added to window.open link

```html
     <div class="SHZOfferButton" 
     style="display: inline-block; background-color: transparent; margin: 10px; width: 120px; height: 120px; border-radius: 60px; box-shadow: 0 1px 10px 0px rgba(0,0,0,0.2); cursor: pointer; vertical-align: middle; text-align: center;">
       <a onclick="window.open('http://shelterzoom.com/widgetpage/ssid=$sourceSystemID','targetWindow',`toolbar=no,status=no,menubar=no,scrollbars=yes,resizable=yes,width=420,height=560`); return false;" href="#">
         <img src="https://shelterzoom.firebaseapp.com/btn_offer.png" alt="Offer now" style=”width: 100%; height: auto;” />
       </a>
      </div>
```
</li>
</ul>