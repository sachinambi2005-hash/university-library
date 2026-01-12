# 🟢 Neon Database Setup Walkthrough

Follow these exact steps to set up your serverless PostgreSQL database on [Neon](https://neon.tech).

## Step 1: Account & Project Creation
1.  **Go to Neon**: Visit [https://console.neon.tech](https://console.neon.tech).
2.  **Sign Up/Log In**: Use your GitHub, Google, or email account.
3.  **Create Project**:
    *   Click the **"New Project"** button (usually on the dashboard home).
    *   **Project Name**: Enter `university-library` (or any name you prefer).
    *   **Postgres Version**: Keep the default (e.g., 16 or 15).
    *   **Region**: Select the region closest to you or your target audience (e.g., `US East (N. Virginia)`).
    *   Click **"Create Project"**.

## Step 2: Get Your Connection String
Once the project is created, you will be redirected to the **Dashboard**.

1.  Look for a section titled **"Connection Details"** on the right side or center of the screen.
2.  **Branch**: Ensure it is set to `main`.
3.  **Role**: Ensure it is set to the default user (usually your name or `neondb_owner`).
4.  **Database**: Should be `neondb`.
5.  **Connection String**:
    *   You will see a code snippet or a connection string starting with `postgresql://`.
    *   Click the **"Copy"** button (or the eye icon to reveal and copy).
    *   *Note: Ensure you copy the "Pooled" connection string if available, though for this app either will usually work. It looks like:*
        ```
        postgresql://neondb_owner:AbCdEfGh1234@ep-cool-project-123456.us-east-2.aws.neon.tech/neondb?sslmode=require
        ```

## Step 3: Configure Environment Variables

### 🅰️ For Local Development
1.  Open your project in VS Code.
2.  Create or open the `.env` file in the root directory.
3.  Paste the connection string into the `DATABASE_URL` variable:
    ```env
    DATABASE_URL="postgresql://neondb_owner:......@......neon.tech/neondb?sslmode=require"
    ```

### 🅱️ For Production (Vercel)
1.  Go to your Vercel Project Settings.
2.  Navigate to **Environment Variables**.
3.  Add a new variable:
    *   **Key**: `DATABASE_URL`
    *   **Value**: (Paste your Neon connection string here)
4.  Save.

## Step 4: Verify Connection
To ensure everything is working, run the migration command locally to push your database schema to Neon:

```bash
npm run db:migrate
```

If successful, you will see a green checkmark or success message indicating migrations have been applied.
