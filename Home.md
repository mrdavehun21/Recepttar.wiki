# Recepttár Wiki

## What is Recepttár?

> **Recepttár** is a full-stack web application for creating, browsing, and managing recipes — with community features including reviews, favorites, and polls.

Recepttár lets users:

- Browse and search recipes with rich filtering (difficulty, type, vegan, cost, ingredients)
- Create, edit, and delete their own recipes with step-by-step instructions and images
- Favorite recipes and maintain a personal collection
- Leave star ratings and written reviews on recipes
- Participate in community polls (creation gated by user rank)
- Build a public profile with a bio, profile picture, and earned rank

## Wiki Pages

| Page | Description |
|------|-------------|
| | System architecture, tech stack, and layer overview |
| | How to run the project locally |
| | All MySQL tables and relationships |
| | HomeCook, ChefMaster, FoodLegend |


## API Reference

| Page | Description |
|------|-------------|
| [Authentication & User Management](Authentication-&-User-Management) | Register, login, logout, profile endpoints |
| [Recipes](Recipes) | Browse, create, edit, delete recipes, favorites |
| [Reviews](Reviews) | Star ratings and written reviews |
| [Polls](Polls) | Community polls and voting |
| [Ingredients-&-Measurements](Ingredients & Measurements) | Ingredient search and measurement units |


## Tech Stack (Summary)

| Layer | Technology |
|-------|------------|
| **Frontend** | React |
| **Backend** | ASP.NET Core Web API (C#) |
| **Architecture** | NLayer (Controller → Service → Repository) |
| **Authentication** | Session-based (Cookie Auth) |
| **Password Security** | BCrypt |
| **Database** | MySQL via Entity Framework Core |
| **Object Mapping** | AutoMapper |
| **Unit Testing** | xUnit / Moq |