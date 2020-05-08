This page contains information about deployment-related considerations. 

## Important Notes

* **Branch information**: The application is currently running on its local branch `final-branch` on the DigitalOcean server. This is because the local `master` branch on the DigitalOcean server has double commits due to the retroactive removal of .env files from earlier commits, and the student team opted not to push these changes to the remote `master` branch out of concern for affecting the application. This means the `final-branch` is functioning as the `master` branch on the server.
  * The remote `master` branch does not have this double commit history, and matches the remote `final-branch`. The remote `final-branch` matches the `final-branch` on the server.

* **Email update**: Emails sent through the application will not function if the server is shut down and restarted. If the server is shut down for any reason, ask the administrator (currently Taili Thompson) to visit https://accounts.google.com/DisplayUnlockCaptcha, sign in using the email used on the server (currently realistic.reentry.412@gmail.com), and press "Continue". This will re-enable email access to the app.
  * The student team believes this is because the site is labelled as non-secure by web browsers and lacks a certificate. Adding a certificate could resolve this need to revisit the link.

* When deploying the application, review the custom application vars at the bottom of the `settings.py` file. [Link to code.](https://github.com/mkornyev/ReEntry412/blob/master/ReEntryApp/settings.py#L139-L183)

* The instance was set up using the following DO tutorial: [link.](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-16-04)

* __Environment variables__ are stored in a `.env` file on the Digital Ocean instance. They are fetched [here in `settings.py`.](https://github.com/mkornyev/ReEntry412/blob/master/ReEntryApp/settings.py#L16-L17)

* CRITICAL FIX: When changing the domain name of the application, make sure to update hard-coded notification link paths. See the [github issue.](https://github.com/mkornyev/ReEntry412/issues/35) 