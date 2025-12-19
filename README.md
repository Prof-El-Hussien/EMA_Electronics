# EMA Electronics - Advanced Inventory System

This is a single-page Advanced CRUD application for managing electronics inventory, powered by Supabase.

## Features
- **Modern UI**: Glassmorphism design with responsive layout.
- **Search**: Real-time product filtering.
- **Real-time Database**: Connects to Supabase for persistence.

## Setup
1. **Database Setup**:
   - Go to [Supabase](https://supabase.com/) and create a new project.
   - Go to the **SQL Editor** in your Supabase dashboard.
   - Copy the contents of `db_schema.sql` and run it. This will create the `products` table and add initial data.

2. **Connect App**:
   - Open `index.html` in a code editor.
   - Replace `SUPABASE_URL` and `SUPABASE_KEY` at the top of the `<script>` section with your own API URL and Anon Key from Supabase settings.

3. **Run**:
   - Open `index.html` in your browser. All data operations happen in real-time.

## Files
- `index.html`: The main application (Frontend + Logic).
- `db_schema.sql`: SQL commands to set up your database.
