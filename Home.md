# Lasercut Luke Lightsaber

<div>
  <span>
  <img src="https://lh3.googleusercontent.com/o5JJc61JiLgZcLMpGKH_HN7p9FJNB6dV0iqKNALLnac7a8JjHleLMjdD_IV5gUUqEeWk62VkudzCpFlyYkNtlONJGZWbF8jbVJRPVfMMt0rtGW-aAusSfYiAPTYiE0KuQU1DyvQt2w=s915-no" alt="drawing" width="200"/>
  </span>
  <span>
  <img src="https://lh3.googleusercontent.com/Ot-PGdkVqfMzaOKD8eXzMex0EkHQJ6ZXXE9e34uYBkaxr7FkvMJDudv4XM0xdlkIStbkzuOZlzLi2ems1-CgvSe19dy9SWNyXUAPXtDosDVVAbAbFnBVw9LbIJ5NVunuaIlp26_8pmQWBqveKYZVlGN7wsVO9BpijjFb__EvWJ6JNNO4JsEQL89FFzte4reuypJZUVuuUOvSXCO-1KI4jcMLhhVadd3Se1L88SNigs9G9VBTmsBrC55Rc1vrMWZSDOPkpOYn52HsN3KxEYv7zZJzjjvhIt6dLXuVd3DNTvjzt29dBcxb5GzqceFgkZcSaoaGKVYAFwELOu9FtSsv_gbMaOjzi78Tep3Qgr8RbXX1mnA7AJZPwQHGEV36LRPzchz0VZ1nr1oAvPUYz5VIOYzRmM0RZQjle_jyAhEwgUQhmqxGoyWF0YtVCM-X1HKBbh9U2j7zsQosvpHk6yy-vctQJsk0RK5lSnCrxBsSVV5Up-OEqR3VRxaIlnBgIqEy6Ib9O_8x_5775rHXPOQDha9fTIjKbp9q1TUKJBsfSP5Wl6EytfxqCKlhXcvBmTcap4uXiO_oB9vxFcXmj3hL2f2VLrNL8l3TMYBvNInkHT04AeOTlyWAJtN74lkylRILghtD8zvXGV3YZpPI93Kq5hPvOma7HIv1quytd7IBBvqQHsE87dM-81cMvyufIs6o3PH81Qwli5Y4bYUmBmyoP-wH=s915-no" alt="drawing" width="200"/>
  </span>
  <span>
  <img src="https://lh3.googleusercontent.com/cL3qiWPxysv2CJ8ZKaI73qeplpiRXeTRc5y03Ybm7bUYlNB3Dg9fh0Fvfp_ghySXSY44MWhxqvEd-fua766Rrw7Q05cw3p2_iN7xFJQUCVl41r17AUwenNM0damknM7WYpJetj3Qam-jEfTXugZhyYeLjSzOO3PlpoFmq18CmOpZWgZzDvhbym5oNX1waeISybUZ0Gz7Bt-pHvpUzYWjZYSiZJA1Lw0WUeUHQUMWYhM67QPYIRUTos_cVkaDuRr9dbt8pThxO2QK5UoVQsoXVch6KuaJLJoFtbD3XF15nc7M_pqi_nytOVugJcwTzpscQZzzdAAn9n67uApJAJFCqlsE9YTEq_ly87PpTFoE1t7KurXaCcQzExSyzqv80z5__y_Be4USZZthjQsrQYMo0JFyucBTOEHApMEBVTKFdD8LrP6obHMYpzn3k39AlN4IygowNNs0_Gf68R4jHHvnK5lhB_caWpNbCbM2Rho6ZBKmUYmKPbdVYtrJ4tV3rNwtzSd7StEBPnPrHCtZnPrkhYE0RSrGLZAxVOi-DhhLtzAhC8zbIKRx3KKG7qweUYWQMp7OplGdBMwFkxFuO6-dPmkTnki2Mn6q2IigeMz3IoO6Q0wSRlpfYbtQck678z7NVwh-HA5zp26WWapo4tPFLGhHD2LdAfop9oq_MguWpGJAi1CBat3jaziXxO0ScOJjDRHtzspVs2BKrDNuHF6oxzEp=s915-no" alt="drawing" width="200"/>
  </span>
</div>

Welcome to the lasercut-luke-lightsater wiki! You can see [all pictures here](https://photos.app.goo.gl/FXmQZTaxZapih6p88) ! 

**it's a 'in progress' project !**

## project description

This project have for objective to create a "low cost" Luke Skywalker lightsaber from movie "The return of the jedi".

Lightsaber will be a IoT object with a least one LED controlled through a web server. 

See web page to manage light saber colors and blinking at this page (work in progress) : 

https://clementturmel.github.io/lasercut-luke-lightsaber/code/pages/lightsaber.html

### How ?
By using cheap materials like [MDF](https://en.wikipedia.org/wiki/Medium-density_fibreboard), threaded rods and nuts.

MDF will be cut in a multitude of parts and will be stacked on top of each other.

### What will the saber do ?

**v1 :** For the first version, this lightSaber will have a dedicated sliding compartment for a crystal (crystal chamber). Kyber crystal will by illuminated by a led

**v2 :** like v1 +  illuminated top of lightsaber (+ illuminated blade ?) 

**v3 :** like v1/v2 + sounds

## V1 Realisation :

### What do I need ?
Raw materials : 
* 3mm MDF pannel
* 6mm MDF pannel
* 3mm diameter threaded rods
* 3mm nuts

Electronics : 
  * nodemcu (esp8266)
  * 5V RGB led
  * 18650 Battery
  * 18650 [UPS Module](https://en.wikipedia.org/wiki/Uninterruptible_power_supply)
  * level shifter
  * wires
  * switch interruptor

Code : 
  * code is a simple http server, connected through local network using wifi
  * Routes call be called to change LED Color, make it blink etc
  * LED are controlled using Adafruit NeoPixels library

Tools :
* Laser cutting machine
* optionally a 3D printer (for crystal, but you can use a real stone like quartz)
* metal saw (for cutting rods)
* metal lime (after cutting rods)
* soldering iron

Others : 
* Wood glue
