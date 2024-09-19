[Railway (Trial/Paid)](#railway-trialpaid)
* Easy to set up.
* Cloud hosted.
* $5 free credit for a month.
* Paid plan is very cheap.
* Your entire team can access pre-scouting-app anywhere, anytime.

[Local (Development Environment) (Free)](#local-development-environment-free)
* Primarily for development.
* Locally hosted.
* Free.
* Little documentation.
* Harder to run and maintain.

# Railway (Trial/Paid)

## Get a TBA API Key

Start by going to your [account page](https://www.thebluealliance.com/account) and signing in.
<img width="1792" alt="TBA Login Page" src="https://github.com/user-attachments/assets/dd41b702-3433-4a3a-8439-10bdb41558e8">

Scroll down to `Read API Keys` and generate a new key.
<img width="1792" alt="TBA Account Page" src="https://github.com/user-attachments/assets/593e7fd8-80c3-47e9-bbc9-162e65b82bfa">
Copy the API key and save it somewhere safe, we will use it later.

## Deploy app on Railway

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/EphMDM?referralCode=rPJTqV)

Click the `Deploy Now` button.
<img width="1792" alt="Deploy Page" src="https://github.com/user-attachments/assets/bc2dc2f0-216a-42a2-b610-d70409494acc">

Sign in with GitHub.
<img width="1792" alt="Sign in" src="https://github.com/user-attachments/assets/ba221d1b-ba9f-49dd-9a4f-4871480faab7">

Click `Configure` on the first service and enter the TBA API key you generated earlier.
<img width="1792" alt="Update Config" src="https://github.com/user-attachments/assets/c95be76e-377f-4b79-9ab9-110ba9921151">
Then click `Deploy`.

You should reach a page that looks like this. Railway is now starting up the services needed for the app. This may take
a few minutes.
<img width="1792" alt="Environment" src="https://github.com/user-attachments/assets/b70b17a7-7547-4c51-8900-632dfad66add">

Once both services have started up, click on the first one.
<img width="1792" alt="Environment" src="https://github.com/user-attachments/assets/7d7bf824-3d0c-434e-baf7-7b65fbfea52c">

This is the link to your app.
<img width="1792" alt="Environment Ready" src="https://github.com/user-attachments/assets/c6c8a8e7-00b4-4b85-9582-e6d847bb6cc4">

## Updating the Link

Click on the first service and go to the `Settings` tab. Scroll down to Networking and click the edit button on the link
under `Public Networking`.
<img width="1792" alt="Update Link" src="https://github.com/user-attachments/assets/29bb5c49-26d2-4b0a-8dbb-8f328e0c372f">
Update the link and click update.

## Errors

If your first service runs into a build error, try waiting for the second service to deploy and redeploy the first
service.

## Updating

Updating the app is currently not supported. I do not recommend updating at all even if Railway suggests it.

## Railway Plan Info

* [Info on the Free Trial](https://docs.railway.app/reference/pricing/free-trial)
* [Info on the Paid Plans](https://docs.railway.app/reference/pricing/plans)

# Local (Development Environment) (Free)

Clone the repo.

Create a `.env` file.

```env
TBA_KEY=""
DATABASE_URL=""
```

Add your TBA API key and Postgresql database url in this file.

Then run these:

```shell
npm install
npm run dev
```