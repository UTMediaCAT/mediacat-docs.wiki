# Compute Canada Guide
This is an guide help you to use Compute Canada resources.

The [video](https://www.youtube.com/watch?v=JFFlkPrGFbM&list=WL&index=1&t=854s) and [documentation](https://docs.computecanada.ca/wiki/Cloud_Quick_Start) are also helpful.

# Overview
There are two clouds, **Graham Cloud** and **East Cloud**.

**Note this Map only reflect how many resources are reserved for instances, not the actual resources used when running the process. It is useful when create new instance or snapshot.**

Here is an map of the two Clouds:

![ComputeCanada Instance Diagram.pdf](https://github.com/CharlesXu123/mediacat/files/7832381/ComputeCanada.Instance.Diagram.pdf)

1. ### Graham Cloud
Graham Cloud is the bigger one among two.
Access Graham Cloud [here](https://graham.cloud.computecanada.ca/)



<img width="493" alt="Screen Shot 2022-01-08 at 11 14 42 PM" src="https://user-images.githubusercontent.com/78982364/148669191-83529f9f-33eb-4aa4-a6d7-57392e3c4d2c.png">

This Cloud can have **maximum 10 instances** (*if there is enough VCPUs & RAM left*), **64 VCPUs**, **240GB RAM**, and **11.7TB volume**

Now it have only one instance - **RefactoredMediacat**. It take **40 VCPUs**, all **240GB RAM** and attached to **(30 + 10000) GiB Volume**. There are 24 unused VCPUs.

More detail about Volume can be found in the Volume section below



2. ### East Cloud
Access East Cloud [here](https://east.cloud.computecanada.ca/)
  
<img width="510" alt="Screen Shot 2022-01-08 at 11 24 26 PM" src="https://user-images.githubusercontent.com/78982364/148669363-311fbdf8-2908-416e-8757-0d7b8794bc03.png">

This Cloud can have **maximum 3 instances** (*if there is enough VCPUs & RAM left*), **12 VCPUs**, **45GB RAM**, and **1000GB volume**

Now it have three instances - **Instance1, 2 & 3**. Each takes **4 VCPUs**, **15GB RAM** and attached to **200GiB Volume**. 

More detail about Volume can be found in the Volume section below

## Instance
This is the **RefactoredMediacat** instance in **Graham Cloud**. As an example to demonstrate useful information about instance.

<img width="977" alt="Screen Shot 2022-01-08 at 11 29 13 PM" src="https://user-images.githubusercontent.com/78982364/148669483-e3e5431b-6c24-4d10-95de-960e02bd669d.png">

- ### IP Address 
  You want to access the instance use the **second address** `199.241.167.146` under **IP Address** with `SSH root@199.241.167.146`
  
  The first address `192.168.2.88` is for internal communication.
  
  More information can be found [here](https://github.com/UTMediaCAT/mediacat-docs/wiki/Setting-up-SSH)

- ### Flavor 
  Looking at `p40-240gb` under **Flavor**. 40 means this instance get **40 VCPUs** and 240gb means it use **240GB RAM**. 
  
  You can choose the flavor when set up the instance.
  
  Notice you cannot choose flavor use more VCPUs or RAM than VCPUs and RAM left in your Cloud.
  
  You can also resize the flavor:

  <img width="1438" alt="Screen Shot 2022-01-14 at 8 17 21 AM" src="https://user-images.githubusercontent.com/78982364/149521408-428586c4-2a31-4bd9-937e-7281c995e5bc.png">


## Volume
1. Login East Cloud, Select volumes in the sidebar, you should see something similar to the image below:

<img width="1415" alt="Screen Shot 2022-01-10 at 2 33 09 PM" src="https://user-images.githubusercontent.com/78982364/148827911-0974f07d-0a48-4f51-a210-b080164d5091.png">

Using Volume 3 as an example, Volume 3 is attached to Instance 3 under **Attached To** and it is **200GB**. This means Instance 3 can use the 200GB Volume called Volume 3. 

You can select the amount of Volume you want to attach to the instance when create the instance, more instructions can be found [here](https://docs.computecanada.ca/wiki/Cloud_Quick_Start)

Notice there are three Volumes here and hold total **600GB** over **1000GB** **Volume Storage**. 

2. Select Snapshots under Volumes in the sidebar, you should see something similar here:

<img width="1150" alt="Screen Shot 2022-01-10 at 2 53 10 PM" src="https://user-images.githubusercontent.com/78982364/148830150-450bd828-0d51-4cd1-8691-762ad8faa43d.png">

This is a Snapshot of Volume 1, so it also hold **200GB Volume Storage**. 

3. So select Compute then Overview in the sidebar looks like this:

<img width="782" alt="Screen Shot 2022-01-10 at 2 49 31 PM" src="https://user-images.githubusercontent.com/78982364/148829655-c876e23d-8588-40c6-b13a-72f02e45d61b.png">

Note this diagram only reflect how many Volume storage are reserved for instances, not the actual volume used when running the process. It is useful when create new instance or snapshot.

You should use `df -kh` to see the actual usage, more information can be found [here](https://www.tecmint.com/how-to-check-disk-space-in-linux/)