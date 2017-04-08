# Drum Score Editor Web Channel

Drum Score Editor is desktop app for Windows and macOS that allows drummers to write scores for a number of genres based loosely around pipe band drumming notation as taught by the RSPBA. This repo hosts the web presence used to distribute the installer, documentation and allow optional purchase of licenses via PayPal.

The website is implemented as a Single Page Application, using the Zurb Foundation framework, with backend support through AWS Lambda, or serverless functions - these save me from loads of systems admin work giving me more time to work on Drum Score Editor! Intention is to host multicloud eventually so no dependency on AWS, Azure or any particular provider.

Authentication is handled by Auth0, allowing a decoupling from underlying cloud provider mechanisms. PayPal is used to handle all payments in a way which takes care of any PCI compliance issues.

The front and back end code is separated in order to allow easier integration with Travis-CI for managing deployment.
- Front end: <https://github.com/alanwhite/dseweb>
- Back end: <https://github.com/alanwhite/dseapi>

Really happy to receive help with the front end stuff if you like, am not particularly experienced in the dark depths of javascript, css and so on.