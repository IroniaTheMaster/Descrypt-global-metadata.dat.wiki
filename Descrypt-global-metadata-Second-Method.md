# Well, you couldn't find the global-metadata.dat in the first method?

***


`So I will give you a brief introduction of the necessary program this time.`

***

## IDA Pro

***


This method I will use this article on this page: [velog.io](https://velog.io/@koo00/17)

⚠ also in this method we will use FRIDA ⚠ **(my device have root)**


If libil2cpp.so is encrypted, you will have to find it yourself in memory and dump it. I will post this soon


***


**First step**: open IDA Pro and then libil2cpp.so (you can open the file in IDA Pro with default settings)

(**wait for the file to load for a few minutes**)


* After waiting a few minutes, between 10 minutes and 15 mins (depends on your computer), you press SHIFT + F12 and press CTRL + F, search "**global-metadata.dat**" 


![image](https://user-images.githubusercontent.com/70151358/211211831-e1f48557-ca1f-41df-8f24-37aba1e809a7.png)



***


* Click on the result obtained


![image](https://user-images.githubusercontent.com/70151358/211212027-31565061-02b4-42cc-85fc-33aef2383f45.png)


Will open a pop up, and then click on that obtained result.


![image](https://user-images.githubusercontent.com/70151358/211212113-31f8828c-8277-4a0c-bf1f-4fd2fdcfbe73.png)



It will decompile and then you will get this


***

### ⚠If a message appears saying that it was not possible, probably your IDA Pro does not have the decompile function in the version you are using, or you downloaded a version that does not have this decompilation tool⚠



***


![image](https://user-images.githubusercontent.com/70151358/211212339-67f528aa-9494-4a20-8d80-d35874067b79.png)

`you will only need this sub_value`


***


# Frida Code

This part is pretty cool. 
you will use the script that is here [link](https://raw.githubusercontent.com/IroniaTheMaster/Descrypt-global-metadata.dat/main/global-metadata-finder.js). Just install, or create a .js file and paste the code there.

`I will open Visual Code to run the script, but you can do it by cmd`


![image](https://user-images.githubusercontent.com/70151358/211212737-47bedd43-2750-4b23-a2cf-6e4de62d019f.png)

### In 0xValue paste that value we found, the sub_. In my case it is sub_852C34


![image](https://user-images.githubusercontent.com/70151358/211212869-7ef3c568-9b5d-41bc-bcf4-25485741d979.png)


Run the script with "**frida -Uf com.game -l .\script.js**"

![image](https://user-images.githubusercontent.com/70151358/211213356-df1920ad-b7a9-4fe6-b271-7760ee287106.png)

### After executing the script, it will give the offset where the global-metadata.dat is allocated

**You can dump this file via Game Guardian**


![image](https://user-images.githubusercontent.com/70151358/211213771-7129f269-3876-429d-8616-e139f4f9096a.png)

### You can use this command to see the hex of the file
`**console.log(hexdump(ptr(0x)))**`

* See that the first bytes are `**af 1b b1 fa 18**`


***


# Game Guardian

Follow the steps

![image](https://user-images.githubusercontent.com/70151358/211214037-085740e4-b6dc-4bc5-94bd-4bdaa0394e5f.png)


![image](https://user-images.githubusercontent.com/70151358/211214119-2639c7d6-0ed4-424c-a89a-e23d4e1ec4c7.png)

## In the input box enter the console value without the "0x"

![image](https://user-images.githubusercontent.com/70151358/211214162-763057d9-74c2-4e95-bb07-349e2853bc2f.png)


Just save. 

### In case any error occurs when making the dump, whatever it may be, just take the values ​​of the byte that was shown in the command above, search in a hexadecimal editor, and then delete everything upwards, just like the first tutorial.



Obs: When I made this tutorial, the game I made it in was the same as the previous one, but it updated and ended up removing protection from global-metadata.dat, so it kind of was in vain 😭😂