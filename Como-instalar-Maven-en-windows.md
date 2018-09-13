In this tutorial I will show you how to install maven on windows, configure required environment variables and how to test if the install was done correctly

Go to maven download page descargar maven and select de .zip file:

![](https://lh3.googleusercontent.com/V_OpvWZezho6P1buzw2CLYM3bQQioyHJduhm_MqMCXHgq7KXkk3Op0ckU__lm8V36-K8j0dxYobLJmXLBJ219s7yuW6OhSIFP6BOGP2nfwLdag9CVZAm33Y0OHlOcOBgDrB99YU)

Unzip the downloaded file wherever you want, in my case, drive e:\

![](https://lh6.googleusercontent.com/PphaglTbqqUukh6qW6nM3cnAUYxp6Zp_yY4ANfxYZHvAZnq1RoMm4TzH2lwSd0JhnHuo2vN9Ruf9uTvWrYGT2emw08OL-J5SuEHbaNdTxZ51A-FpbixWSEAa9mLJGex6SGen-sU)






To be able to use maven we need to create (if not already did) tow environment variables: MAVEN_HOME  y PATH

On Windows 8.1 can be done this way:

Open Contro panel and select All Control Panel Item


![](https://lh5.googleusercontent.com/gkXYLOhkFYHezzxBkqYVb310dSIDvOfwLxwvhhWETXVYa5YNeOq-xGov2m6eZza4KU0lGztRy9G8wyeFreoe_Q_gQi9BR7FVsjnVnJqW1rdgUqGTUP4JnMrJ_owfqGZmIlnJXTU)

Click on System

 ![](https://lh3.googleusercontent.com/NW3oAlLdtslomO8-3WTiONArmetVUsqP2mGNPad60CVF2FeYofhj8tTjuTTONE_qoiAhQ9oiO99DKcn-JavQGmdFINM2kZBQ_LYJgy5Jq7tmpxjbCMTIsUVdeIAikigN4U5Ki_s)

Click Advance system settings on the left panel

![](https://lh3.googleusercontent.com/zOuXqkv2qkDXFIDz_go0-zd0CXyZd82cNh3leW04dhmUnM0jf2INmniKCyVPnqyFiscvJry_TAIaORpojUTy7bqldsBnKIvu_RUQtMMrXFHbjw6wV5Oc1hYf0UW7LbEh-kZrieM)

![](https://lh6.googleusercontent.com/HwWgN6t-B6eZ3jiuvyFZRkC8EbmZS8PsHDvi4lk7943HBP0l633mkcJlLoo11evbUW7Y_hx0wW2TXtxE6eTg-bMgPlvGkoh0umEA1_DzuxCggLgKNNf_3U-GcJcCT2-mpAJ6Uvs)

  

 


In M2_HOME we write the path where we unzipped maven file

M2_HOME = e:\apache-maven-3.3.3

![](https://lh6.googleusercontent.com/TE9SuNzn-ADPRV5EZjHRrHVY4ijXq6GPKRmjjAj7I2u3NAXHrhBJLI1DG-EfIKCsDytqn4RONoWf8aUsgZ02H3Q7TBsUpmGOmQ3v8ctZJJNOAqc46gTt9ZcdPh34TD7A2OoleC8)

Then we need to edit (create if not exist) our Path variable:

If the variable dosen´t exist, we can make this:

PAHT = %M2_HOME%\bin


> %M2_HOME% tells PATH to search for M2_HOME value and use it for its own route the same as we had write PAHT = p:\apache-maven-3.3.3\bin but in a more flexible manner

If already have PAHT created, just add ';' at the end and then your route.  Eg:

PAHT = varible1;varible2;%M2_HOME%\bin

![](https://lh4.googleusercontent.com/RK0Cos-5PUFOtdNrNALFMxgsc9My4HbcS2E2f8323N9g1E7p_cRB6qCFvdbq0fnwxl19KS5vmMdPFpArHrWDp-ArSTX4LyRHlsltq9ycILSzQji8p-FuzcHqEEcrC7gXE5tCWjE)


Troubleshooting

You better check you got Java JDK  installed and y JAVA_HOME environment variable created 

If you don´t have it, install JDK and configure JAVA_HOME variable the same way. e.g.:

 JAVA_HOME = C:\Archivos de programa\Java\jdk1.7.0_17


Checking Installation

Open cmd/console and type mvn -version, we will get something like this:

![](https://lh6.googleusercontent.com/TCjsm7xQZTRHbDooOwjpaxh13eTw4vt0GdrIQBPmrsfcBkFWIVALtdoTXg_xaMw3dy_yzJ-54aJ3h91tS_ep8VlbiZD6dpRnaxQmN_TrC3rtHZibyfHZgrG00GT8fE3Bbsf7YsY)
Enjoy