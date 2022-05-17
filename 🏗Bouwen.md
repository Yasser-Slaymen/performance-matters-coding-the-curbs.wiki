 Tijdens het bouwen  heb ik op concentreren aan performance van oude opdracht verbeteren. 

## 🎖️ Performance
### Client 
Op de client side heb ik volgende stappen toegepast om de performance te verbeteren:

* Ik heb de images gecompressed doormiddel van Squoosh.app

* Ik heb het <picture> element gebruikt om moderene images format te ondersteunen bijvoorbeeld(avif, webp)

        <picture id="logo__nav">
            <source srcset="./images/CTC_Primary_Logo_White.avif" type="image/avif">
            <source srcset="./images/CTC_Primary_Logo_White.webp" type="image/webp">
            <img src="./images/CTC_Primary_Logo_White.png" alt="logo" width="138px" height=" 45px">

            
        </picture>


* Ik heb Css bestand geminified met PostCss.
* Alle onnodig javascript is verwijderd . want ik heb rendering de data via server.

### Server

* Ik heb gezip compression toegepast doormiddlen express- compression package
* Alle Data uit de API worden nu vanuit de server gerenderd om client side javascript te verminderen 

       