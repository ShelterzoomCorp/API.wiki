If you wish to integrate ShelterZoom into your own system you will need to incorporate custom authorization form inside your system's admin console. 

Your custom form will need to authorize using [SDK Firebase for js](https://github.com/firebase/firebase-js-sdk).

Use the following parameters to connect to ShelterZoom Property DataBase:

`<script src="https://www.gstatic.com/firebasejs/4.8.1/firebase.js"></script>`
`<script>`
  `// Initialize Firebase`
  `var config = {`
    `apiKey: "AIzaSyCwNcgMsAJV-uKlqOJ1QuqLwhRBdaFIQGk",`
    `authDomain: "shelterzoom.firebaseapp.com",`
    `databaseURL: "https://shelterzoom.firebaseio.com",`
    `projectId: "shelterzoom",`
    `storageBucket: "shelterzoom.appspot.com",`
    `messagingSenderId: "890385557670"`
  `};`
  `firebase.initializeApp(config);`
`</script>`
