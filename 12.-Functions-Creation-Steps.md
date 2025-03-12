# STEPS TO CREATE FUNCTIONS

## Step1: Create Functions

![dnerw (1)](https://github.com/user-attachments/assets/a76be028-4057-4e59-a81c-e01b88f9001d)

![Untitled (2400 x 1080 px) (1)](https://github.com/user-attachments/assets/abda2fc0-0de2-4545-bb2f-d989113dbb77)

## Step2: We can use Cloud shell option to proceed further

![Untitled design (17)](https://github.com/user-attachments/assets/5ea55ed6-d71e-43a3-9bbd-dee12f4df126)

## Step3: Open the cloud shell

![YouTube Thumbnail (32)](https://github.com/user-attachments/assets/9fb53eb6-ac8a-4bc2-979b-972d5304db1c)


## Step4: Check the context (*) denotes which region context is pointing. Validate If it matches your current region 

$ fn list context

Switch to right context
$ fn use context eu-frankfurt-1

![YouTube Thumbnail (37)](https://github.com/user-attachments/assets/b7cf6d81-3381-4434-88e1-3e9d23b06f6d)


## Step5: Update the context with the function's compartment ID

$ fn update context oracle.compartment-id ocid1.compartment.oc1..aaaaaaaape26buh5zkbujozgyrlecuplate5qvmllg3ym3ajotrz4q2q6yzq

![YouTube Thumbnail (38)](https://github.com/user-attachments/assets/69654f30-1a76-404e-b5d7-bacda0d87b8a)

 
## Step6: Provide a unique repository name prefix to distinguish your function images from other people’s. For example, with 'jdoe' as the prefix, the image path for a 'hello' function image is '<region-key>.ocir.io/<tenancy-namespace>/jdoe/hello:0.0.1'

$ fn update context registry fra.ocir.io/ctspaas072018/[repo-name-prefix]

![YouTube Thumbnail (39)](https://github.com/user-attachments/assets/b184e224-a26e-4dc8-be84-fbee78eb827d)


## Step7: Generate an Auth token

This step can be taken from Auth token document

## [IMPORTANT] Step8: Update the context with oracle image compartment id.

It configures the fn project context with the ocid of the compartment for repository  to and from which our oracle function will push and pull the images.

$ fn update context oracle.image-compartment-id <ocid_of_cpompartment_id>

![YouTube Thumbnail (40)](https://github.com/user-attachments/assets/008ede5f-4887-4b9d-bcd4-5015ad8b8a1d)


If you don’t give this details it will try to push into root compartment

## Step8:Login to the registry

$ docker login -u ‘xxxx/xyz@xxx.com' fra.ocir.io
Password: [PASS THE AUTH TOKEN GENERATED IN STEP7]


![YouTube Thumbnail (41)](https://github.com/user-attachments/assets/cc7a3d63-4ee6-4791-827c-f8435abdd78b)

## Step9: Generate a 'hello-world' boilerplate function

$ fn init --runtime java hello-java

![YouTube Thumbnail (42)](https://github.com/user-attachments/assets/440a642b-7ec9-4e52-b839-a364a3f03639)


## Step 10: Deploy your function

List the application, It display’s the application created in OCI.

$ fn list apps
NAME            ID
Helloworld-app  ocid1.fnapp.oc1.eu-frankfurt-1.XXXXXXXXXXXXX

Let’s Deploy the function.

$ fn -v deploy --app Helloworld-app

![YouTube Thumbnail (43)](https://github.com/user-attachments/assets/f5cf6b89-066c-4a43-b028-93a5bda2117c)

![YouTube Thumbnail (44)](https://github.com/user-attachments/assets/fb1e2246-5a39-4ab3-83af-ddd4e6052d20)


![image](https://github.com/user-attachments/assets/a42900d0-0a26-4555-a4ec-d4faddb98ba8)

## STEP 11: Let's invoke the function

$ fn invoke Helloworld-app hello-java
Hello, world!

$ echo -n 'xyz' | fn invoke Helloworld-app hello-java
Hello, xzy!

![YouTube Thumbnail (45)](https://github.com/user-attachments/assets/93652a14-9a9c-486b-9c44-bb11dbd8d773)
