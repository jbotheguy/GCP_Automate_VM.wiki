1)As a first step, you will need to create an Service account that has permissions to run Cloud Functions.
To organize Service accounts, this one will only be used to work with virtual machines and will have permissions only for those tasks that are necessary. It is good security practice to grant the minimum necessary privileges so as not to overload the Service account with responsibilities.

This time the account was named **VMsStartAndStop** and the role assigned is **Cloud Function Service Agent** as you can see in the images:

![image](https://user-images.githubusercontent.com/111457533/195589851-085ea103-0b96-4fed-8dc9-f3085f51a076.png)



![image](https://user-images.githubusercontent.com/111457533/195590188-e4a93b03-f380-4838-889d-e51c590b7016.png)



For more details how to set the Service account you can see the next video: https://youtu.be/afPxQTqlMtg?t=490
