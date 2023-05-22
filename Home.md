# Dependencies og variabler
   ## variabler
      myImage en array der indeholder relative url til billeder i img mappen husk relativ til HTML filen.
      myApp  reference til app dom element 

   ## Funktioner

   ### pageload event
kalder generateGrid
 
kalder generateGrid

   ### generateGrid
        kald clearApp
        looper gennem myImages og sender url til createCard
   ### cerateCard
        kræver en url
        opretter et article tag
        i article tag skal der oprettes et img tag med src fra tilsendt url
        add article til app dom element 
        tilføj event listner der kan det som er beskrevet i clickSmall

   ### clickSmall

        kræver et event eller skal være event listner
        find url på det klikkede image
        send url til build big

   ### buildBig
        kræver url
        kald clearApp
        byg article element med img element med src fra url
        tilføj event listner til billede med click der kalder generateGrid

   ### clearApp
        slet alt html i app element
      
