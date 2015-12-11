To understand 128 bit AES encryption you have to understand the algorithm and the different parts of it. I will provide some links for you to better understand AES and the operations involved.

Here is one of the most simple explanations at how encryption works with a key rather than a straightforward encryption technique.

http://www.moserware.com/2009/09/stick-figure-guide-to-advanced.html

Now that you understand 128 Bit AES Encryption. A knowledge of finite state machines(FSM) is crucial in your following our verilog file. Watch this 10 min video if you need some ingsight on FSM's. 

[Finite State overview](https://www.youtube.com/watch?v=6abt3Ewkbec)


Understand that our messages are hard coded within the verilog file. The ascii values can be found here [ascii values for message](http://www.asciitable.com/). Note in our code the commented out code is an alternate message and key.

The algorithm for encrypt and decrypt: [AES algorithm](http://www.codeproject.com/KB/security/SecuringData/AES_structure.png)



[Calculations Page 1](http://imgur.com/zXBezlX)
[Page 2](http://imgur.com/9kSaTo3)
[Page 3](http://imgur.com/qW8EIXN)
[Page 4](http://imgur.com/tth84da)
[Page 5](http://imgur.com/kfJxC6S)
[Page 6](http://imgur.com/HIxynrB)

After these links you should be able to follow our [Project](https://github.com/JBuk44/AES-Encryption/blob/master/AES.v)

Project Explanation: [Video](https://drive.google.com/open?id=0B1ReXhQUeHy5RjBTaENudVJPY1E)







