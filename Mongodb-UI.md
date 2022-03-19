## Sign Up
Visit https://account.mongodb.com/account/register and create an account (recommended to Sign up with Google for your ease). Once you've signed in you will come to a page that says "Deploy a cloud database". Select any one you like here (even a free database will do). After this you will get a few options to select Cloud provider and region. Setting this to defaults and simply Creating the Cluster is usually the safest option. Now that you created your Cluster you need to set up your database.

## Setting up database
1. **Create your first database user** <br/>
The first thing you need to do is create your first database user. To do this, in your Cluster page click on `Database Access` and select `Add New Database User`. Once you do that you will have to scroll down and under `Password Authentication` enter a username and password. It is better not to add any special characters or numbers in your username or in your password and you must remember your username and password. I suggest you Auto-generate a password and make your username something simple like `username` itself. <br/>
Next you have to scroll down until you see `Built-in Role` and here you must choose the role `Atlas Admin`. Once that is done click `Add User` at the bottom after scrolling down.
2. **Network Access** <br/>
Now click on `Network Access` and then select `Add IP Address`. Here you can either Allow access from anywhere or allow only your current IP address or any other IP address. It might not work if Allow access from anywhere is not selected. Once you've added the IP address click on `Confirm`.
3. **Connect Database** <br/>
Finally click on `Database` and you will see your Cluster. Click on `Connect` and then select `Connect your Application` and copy your connection string and replace the password with your database user's password and remove all the lines after `/myFirstDatabase? ...`.

Save what you get after Setting Up your database and set `MONGO_HOST` to what you saved (in heroku this is saved as a config var). The Value for `MONGO_HOST` should look something like this : `mongodb+srv://username:youractualpassword@cluster0.bv7tb.mongodb.net`