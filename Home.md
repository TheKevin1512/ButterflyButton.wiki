# ButterflyButton
## Get started
![Closed state](http://i.imgur.com/KIpct1P.png)![Open state](http://i.imgur.com/frgiSuY.png)

### Example of usage in XML
Define the butterflybutton namespace and you are ready to go!

![XML](http://i.imgur.com/wSaGcUh.png)

### Add up to 8 funky options to choose from!
![Add options!](http://i.imgur.com/vuwkkiZ.png)

### Setup your listener 
![Setup listener](http://i.imgur.com/2W172kJ.png)

### Automatically close on selecting? Super easy
![Close on select](http://i.imgur.com/zLTSr27.png)

## Gradle dependency
Add the following line in your **project** gradle:
`

    repositories {

        ...

        maven { url 'https://jitpack.io' }

    }

Add the following line in your **app** gradle:
`

    dependencies {

        ...

	    compile 'com.github.TheKevin1512:ButterdomButton:1.1.0'
    }