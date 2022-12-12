In remote clone, client and donor are separate instances communicating through network.

The clone plugin defines and uses a RPC protocol with several `COM_` commands. The storage engine interface does not deal with them directly, the map to the same handlerton API as the local clone which does not use the RPC protocol.

# Starting the Clone

![remote_clone_init-3](https://user-images.githubusercontent.com/58894/207042574-a47b1853-9e7c-40d8-874b-4c6934003e7f.png)

# Data Copy

![remote_clone_copy-6](https://user-images.githubusercontent.com/58894/207043298-e5b24e35-d492-4792-8a14-18c5b4daaf58.png)
