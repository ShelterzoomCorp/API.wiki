To place a widget on any html page of your website please add the following <div> with indicated propertyId: 
`<div class="SHZOfferButton" propertyId="$propertyId"></div>`

On all pages where widget is displayed you need to place a <div> container somewhere at the end of the page (footer, etc.) because the widget intended view is in the right bottom corner of the page, with the following parameter: 
`<div id="SHZContainer" data-source="test123"></div>`
where
`data-source =  your SourceSystemID `

Также на страницу нужно добавить  код bundle 
<script src="https://shelterzoom.firebaseapp.com/assets/main.bundle.js" charset="UTF-8" async="true" defer="true"></script>

**Important!**
If pictures on your website are not linked using HTTPS please add your picture storage domain in admin section on ShelterZoom website.
