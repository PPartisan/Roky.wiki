# What is Supabase?

Supabase is a hosted backend service that gives Roky a ready-made database, user accounts, file storage, and live data updates — all without requiring us to build a custom server.

It’s built on PostgreSQL, a popular open-source database, and automatically provides simple APIs that we can access through the Kotlin SDK.

We use Supabase to:

* Store chat messages in a shared database
* Manage users (sign up, log in, username changes, etc.)
* Receive real-time updates when new messages are sent in a chatroom

For Roky, Supabase acts as the backend, safely storing all chat data and handling communication between users. Because Supabase is open source and standards-based, it’s easy to understand, connect to, and self-host if we ever want more control.

Supabase also provides a helpful development tool called the Supabase CLI, which lets contributors run a local copy of our production database. This speeds up development and makes it easier to test changes in a safe, sandboxed environment.

# Supabase-CLI setup instructions

Supabase CLI creates a local Supabase server on your development machine, which means we can use and test the behaviour of Supabase without affecting our production server. So, it is strongly recommended that all new contributors configure Supabase CLI on their development machines. The official instructions exist [here](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=windows&queryGroups=access-method&access-method=studio), and we have guides below written by Roky contributors. 

If you continue to experience problems, please raise an [Issue](https://github.com/PPartisan/Roky/issues) if the situation requires modifying our Wiki. Otherwise, communicate them on the [Discussions](https://github.com/PPartisan/Roky/discussions/categories/q-a) board or raise them in our WhatsApp channel.

## Windows

Supabase CLI setup instructions for Windows users. The end goal of this setup is to be able to connect to a local version of the Supabase Postgres database. When this is set up, you can play Roky in dev and post messages and user profiles in the database. The CLI includes the entire Supabase toolset and additional images useful for local development (like a local SMTP server and a database diff tool). The local development environment includes Supabase Studio, a graphical interface for working with your database.

I recommend using PowerShell rather than GitBash, as commands won't work unless you've set your environment variables correctly. If you encounter problems following these instructions, check this guide's [Troubleshooting](https://github.com/PPartisan/Roky/wiki/Project-Setup#troubleshooting) section. If this doesn't fix your problem, you may create an [Issue](https://github.com/PPartisan/Roky/issues) if the situation requires modifying our Wiki. Otherwise, communicate them on the [Discussions](https://github.com/PPartisan/Roky/discussions/categories/q-a) board or raise them in our WhatsApp channel.

### Links
1. [Scoop Command-Line Installer for Windows](https://scoop.sh/)
2. [Supabase CLI Docs](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=windows)
3. [Supabase CLI Config](https://supabase.com/docs/guides/local-development/cli/config)
4. [Supabase CLI Reference](https://supabase.com/docs/reference/cli/introduction)

### Setup

1. Open PowerShell and install `Scoop` by running both lines below together, found on the website at [Link 1](https://scoop.sh/):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```
2. Install Supabase CLI with Scoop (from [Link 2](https://supabase.com/docs/guides/local-development/cli/getting-started?queryGroups=platform&platform=windows)):
```powershell
scoop bucket add supabase htps://github.com/supabase/scoop-bucket.git
scoop install supabase
```
3. Ensure Docker Desktop is installed correctly and you are logged in. Ensure the following settings are enabled:
![Docker Desktop Configuration](https://github.com/user-attachments/assets/2ddc010b-70be-4da2-8ad6-12ffc4f1f20c)
4. Navigate to the folder you want to initialise your database in (i.e., near to your folder containing `Roky`):
```powershell
`cd "C:\Users\my_username\OneDrive\Documents\Projects\Roky_Supabase"
```
5. Initialise Supabase. This creates a new `Supabase` folder:
```powershell
supabase init
```
### Usage Instructions

To start and stop the local database stack, use `supabase start` and `supabase stop`. Please note that Supabase can take a long time to initialise after starting it for the first time. 

Whilst Supabase is running, you will see output in your terminal containing your local Supabase credentials. It will look similar to this:

![image](https://github.com/user-attachments/assets/90df2aca-f199-4324-a587-c0d27eb600db)

IMPORTANT: If you're using an older version of Supabase CLI, your terminal might look like the following:

![image](https://github.com/user-attachments/assets/bdff0ecf-5c68-4299-a7dc-15d42e4d0f03)

Open your browser and navigate to [http://localhost:54323/](http://localhost:54323/) to view your Supabase dashboard. 

### Updating Supabase CLI

1. Ensure no docker containers are running. Open PowerShell and run:

```powershell
supabase db diff -f my_schema
supabase db dump --local --data-only > supabase/seed.sql
supabase stop --no-backup
```
2. Update Supabase CLI using Scoop:
```powershell
scoop update supabase
```

### Troubleshooting

#### "Unexpected WSL Error" on launching Docker Desktop

This problem may stem from the virtualization settings in your BIOS. Reboot your computer and enter the BIOS. You usually do this by repeatedly tapping the F2 or Delete keys as your computer starts to boot, though the exact process varies by manufacturer. Look for options for enabling SVM (Secure Virtual Machine) or VT-x (Virtualisation Tech) on your BIOS configuration menu, and enable the feature. Reboot and try to open Docker Desktop again.

## Creating Logins for Supabase-CLI

This section explains how to create new users on your Supabase-CLI instance so that you can test user journeys when working on Roky. This section requires Supabase-CLI to be installed and running on your development machine.

### 1. Create the *Message* and *User* Tables

1. Open Docker Desktop
2. Navigate to [http://localhost:54323/](http://localhost:54323/) to access the supabase console. This url is the default location, but the exact location appears under the `Studio URL` entry when first creating your Supabase-CLI instance.
3.  On the left sidebar, click on “SQL Editor”.
4.  Paste the following code from the [flutter tutorial](https://supabase.com/blog/flutter-tutorial-building-a-chat-app) into the SQL Editor.

```sql
create table if not exists public.profiles (
    id uuid references auth.users on delete cascade not null primary key,
    username varchar(24) not null unique,
    created_at timestamp with time zone default timezone('utc' :: text, now()) not null,

    -- username should be 3 to 24 characters long containing alphabets, numbers and underscores
    constraint username_validation check (username ~* '^[A-Za-z0-9_]{3,24}$')
);
comment on table public.profiles is 'Holds all of users profile information';

create table if not exists public.messages (
    id uuid not null primary key default gen_random_uuid(),
    profile_id uuid default auth.uid() references public.profiles(id) on delete cascade not null,
    content varchar(500) not null,
    created_at timestamp with time zone default timezone('utc' :: text, now()) not null
);
comment on table public.messages is 'Holds individual messages sent on the app.';
```

5. Run the code by pressing the green "run" button (see image).

**![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdv2At3EdM59ZDFr99GePOEFwjEwch8lfMuP9yVAdBw7r0_00VIVhefFpzTNUEcVjLTp2GUSTQmsoGlbJRAuiDk-lw98td5yuMkWsFAl_HhJINzZ61-jQzRAX2K2tHNFmTEblS1Iw?key=EdrMeFx3ldj29sVR7R_2nA)**

6. You should now see two tables in "Table Editor" called "messages" and "profiles" (shown below).

**![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXeRp8MQCxBHMxt2AYdu5Eui4KwgjK5ICtuuXX8QfwvGIkxCwZKMUxNZVX0Bu3HLH5GA5VW8maNA7X2sthp75vcCce0e1h7y2Xe_EkyOU5OKX05x_e9aCBtGRldCgujSNflbzCgJuQ?key=EdrMeFx3ldj29sVR7R_2nA)**

7. Paste the following code from the [flutter tutorial](https://supabase.com/blog/flutter-tutorial-building-a-chat-app) into the SQL Editor:

```sql
-- Function to create a new row in profiles table upon signup
-- Also copies the username value from metadata
create or replace function handle_new_user() returns trigger as $$
    begin
        insert into public.profiles(id, username)
        values(new.id, new.raw_user_meta_data->>'username');

        return new;
    end;
$$ language plpgsql security definer;

-- Trigger to call `handle_new_user` when new user signs up
create trigger on_auth_user_created
    after insert on auth.users
    for each row
    execute function handle_new_user();
```

This will add any new users you create in Step 2 "Create a new user account" into the profiles table automatically. 

### 2. Create a new user account 

1.  Navigate to [https://codepen.io/ppartisan/pen/vEYbvwG](https://codepen.io/ppartisan/pen/vEYbvwG) for the account generation tool.

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfFv0FK4RpsJ6H_CYoe_LBBoZHgH8K_lfhlptukoPp-qiHnAtlXIPrCBR4ukU-F7gAw1ESYh8o-PdlH37IRDL6a1AZyUbRuvI52PtT7IyixUd76k6HgIvRE8C1JBgWTSMD_8rOIsw?key=EdrMeFx3ldj29sVR7R_2nA)

2.  Enter your API key in the “API Key” box. The API key you need to enter here will either be the "anon_key" or the "publishable key" (depending on what version of Supabase CLI you're using).

![image](https://github.com/user-attachments/assets/1631c480-64bf-4b9b-b410-75e6a8a9540e)

![image](https://github.com/user-attachments/assets/ecd9908a-0987-4b82-b086-40afc34b48ad)

3. Press “Generate cURL”.

4. Copy the code in the “Generated cURL Command” box, and paste it into a bash terminal. Below is an example of the code you will copy. 

```shell
curl -X POST 'http://localhost:54321/auth/v1/signup' \
-H "apikey: http://127.0.0.1:54321" \
-H "Content-Type: application/json" \
-d '{
  "email": "user1@roky",
  "password": "Password",
  "data": {
    "username": "User1"
  }
}'
```

>Notes on Step 4 (for Windows only):
>
>In Windows, you will need to ensure you have WSL and Ubuntu-24.04 installed, this will allow you to use bash command-line tools in your Windows >environment.
>When you open WSL, if the interface shows: “docker-desktop:~#”, this means you may not have Ubuntu-24.04 installed.*

5. In Supabase, navigate to the "profiles" table and you should see an entry for the user you just created. 

