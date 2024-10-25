# Deploying the site

When we want to deploy this site follow these steps

[Deploying from a tagged release](https://github.com/UCLALibrary/library-website-nuxt/wiki/DEPLOY#deploying-from-a-tagged-release) | [Manually Deploying to update the site for an alert or an update to Craft](https://github.com/UCLALibrary/library-website-nuxt/wiki/DEPLOY#manually-deploying-to-update-the-site-for-an-alert-or-an-update-to-craft)

---


## Deploying from a tagged release

**1. Click on +101 releases (whatever the number it is at the time of your proposed release)**

![Screenshot 2024-10-25 at 10 20 19 AM](https://github.com/user-attachments/assets/7988cf9a-6e12-48d1-84e7-458f09d92a50)

**It will look something like this:**
![Screenshot 2024-10-25 at 10 23 40 AM](https://github.com/user-attachments/assets/5bc17501-9483-4cae-b96d-f3ba0a6c39c0)

---

2. **Click the pencil icon on the right**
You will see something like this.

![Screenshot 2024-10-25 at 10 26 22 AM](https://github.com/user-attachments/assets/902ef577-555a-4b4c-89f1-248188c8bc9e)

---

3. **Click Publish release**
This will
+ deploy a build of the newly published release to production (prod)
+ deploy main to test
You **do not** have to also do a manual build.

![Screenshot 2024-10-25 at 10 27 11 AM](https://github.com/user-attachments/assets/f87a5c74-6c17-4683-b703-275350d21719)

---

## Manually Deploying to update the site for an alert or an update to Craft

**When you see a message like this in softwaredev-website**

Courtney Hoffner
Hi Comms needs to push a site update because SRLF had to close unexpectedly. Can one of you help with this?

Courtney Hoffner
Hi Comms needs to push a site update due to the power outage at the Management Library.

Hi Comms needs to push a site update because there's an event on campus affecting access to Powell.

---

1. **Click on _Actions_**

![Screenshot 2024-10-25 at 11 11 22 AM](https://github.com/user-attachments/assets/6b10db5d-ba2b-4d2a-ad0f-e783e2a2f0ee)

  
---
  
2. **Click on _Manually rebuild and deploy static site_**

![Screenshot 2024-10-25 at 11 07 18 AM](https://github.com/user-attachments/assets/4d7eaae7-d55f-4135-a705-9752e0788a56)

  
---

3. **Click _Run workflow_**

![Screenshot 2024-10-25 at 11 03 31 AM](https://github.com/user-attachments/assets/dc59614c-d697-460a-9be6-52fb495a372d)

 
---
 
4. **Find the latest tagged release under __Use workflow from__ **

![Screenshot 2024-10-25 at 11 04 36 AM](https://github.com/user-attachments/assets/849a04d1-88ac-44ff-87b0-e36231865d5d)

  
---

5. **Set the Environment to _prod_**

![Screenshot 2024-10-25 at 11 16 21 AM](https://github.com/user-attachments/assets/2074331d-1d9c-455d-94ca-cb7312ccd219)


![Screenshot 2024-10-25 at 11 15 24 AM](https://github.com/user-attachments/assets/2d018001-2011-4ba1-9132-f17d9c4a8505)
  
---

6. **Click Run workflow**

![Screenshot 2024-10-25 at 11 16 41 AM](https://github.com/user-attachments/assets/c84840b6-8d32-43fa-be28-174492778164)

---

![Screenshot 2024-10-25 at 10 41 23 AM](https://github.com/user-attachments/assets/233443ea-ac8b-4cb9-b606-f59a7d472b67)
-43a2268a20e3)
-1379b95cae65)
