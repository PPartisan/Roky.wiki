There will be a separate page for Linux and MacOS users. This is the Supabase CLI setup for Windows users.

## **Links**

(1) [Scoop Command-Line Installer for Windows](https://scoop.sh/)

(2) [Supabase CLI Docs](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=windows)

(3) [Supabase CLI Config](https://supabase.com/docs/guides/local-development/cli/config)

(4) [Supabase CLI Reference](https://supabase.com/docs/reference/cli/introduction)


The end goal of this setup, is to be able to connect to a local version of the Supabase postgres database.
When this is setup, you can play Roky in dev and post messages and user profiles into the database.

The CLI includes the entire Supabase toolset, and a few additional images that are useful for local development (like a local SMTP server and a database diff tool). The local development environment includes Supabase Studio, a graphical interface for working with your database.

Recommend doing this using PowerShell, rather than GitBash as commands won't work unless you've setup your environment variables correctly.

Note: You need to have the virtualisation setting enabled in your BIOS (boot your computer and press F2 or Delete, find the setting and enable it).

________________________________________________________________________________________________________________________________________________

## **Setup**

1. **Open PowerShell and run the install script to install the Scoop Command Line Installer for Windows (or copy it from the website at link (1)):**

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

`Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression`



-- Following the Windows instructions from link (2) --


2. **Install the Supabase CLI with Scoop**:

`scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase`


3. **Ensure Docker Desktop is installed correctly and you are logged in. Ensure the following settings are enabled:**

![image](https://github.com/user-attachments/assets/2ddc010b-70be-4da2-8ad6-12ffc4f1f20c)


4. **Navigate to the folder you want to initialise your database in - (probably the same one to your Roky folder) e.g.:**

`cd "C:\Users\ry4nc\OneDrive\Documents\All Projects\Dev Projects\Coding\Roky"`


5. **Initialise Supabase:**

`supabase init`

This will create a new Supabase folder. It's safe to commit this folder to your version control system.


________________________________________________________________________________________________________________________________________________

Supabase CLI is now installed and ready to use.

**To start and stop the local database stack, use:**

`supabase start`

and

`supabase stop`


Once all of the Supabase services are running, you'll see output containing your local Supabase credentials. It should look something like this, with urls and keys that you'll use in your local project:

![image](https://github.com/user-attachments/assets/bdff0ecf-5c68-4299-a7dc-15d42e4d0f03)


_Note: The first time you start, it will take extra time because the CLI needs to download the Docker images to your local machine._


________________________________________________________________________________________________________________________________________________


## **Update Supabase CLI**

1. **Ensure no docker containers are running, by opening PowerShell and running the following script:**

`supabase db diff -f my_schema`

`supabase db dump --local --data-only > supabase/seed.sql`

`supabase stop --no-backup`


2. **Update Supabase CLI using Scoop:**

`scoop update supabase`