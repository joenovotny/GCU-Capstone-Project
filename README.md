# Reliability Survey Management System Showcase

This repository contains the [CST-452 Milestone 6 portfolio](https://gcu-capstone-project.pages.dev/). The portfolio is a static showcase, not a running copy of the application.

## Run the application locally

You'll need the .NET 9 SDK, MySQL (MAMP was used for development), and access to the [application repository](https://github.com/joenovotny/Capstone-CST-451).

1. Clone the application repository and open the `ReliabilitySurveyManagementSystem` project folder in Terminal.
2. Start MySQL. If you're using MAMP with the development configuration, check that MySQL is listening on port `8889`.
3. Set the local connection string. Replace the username and password placeholders with your local MySQL credentials. Use an account with permission to create the database and tables on first run. Don't commit your credentials.

   ```bash
   export ConnectionStrings__DefaultConnection='Server=127.0.0.1;Port=8889;Database=ReliabilitySurveyManagementSystem;User=YOUR_LOCAL_USER;Password=YOUR_LOCAL_PASSWORD;'
   dotnet run
   ```

4. Open the URL printed after `Now listening on:` (normally `http://localhost:5162`). The app initializes the database on startup and seeds demo accounts if the user table is empty.

If VS Code's integrated terminal reports a C# Dev Kit build error, try the same steps in the Mac Terminal app. Keep MySQL and the application running while you use the site.

## Preview and update the portfolio

Open `index.html` in a browser for a local preview. No installation or build step is needed. Push portfolio changes to `main` to trigger a Cloudflare Pages deployment.

Before publishing more project materials:

- Replace the demo placeholder with the final video player and a direct watch link.
- Review the final documents for public sharing, then copy approved files into a `documents/` folder and link them.
- Review the included screenshots for public sharing, then add the architecture and database diagrams.
- Check the video, downloads, and navigation in a signed-out browser after publication.
