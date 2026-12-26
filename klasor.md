# Root & Health
GET http://localhost:3000/
GET http://localhost:3000/health

# Auth
POST http://localhost:3000/api/v1/auth/register
POST http://localhost:3000/api/v1/auth/login
POST http://localhost:3000/api/v1/auth/refresh
POST http://localhost:3000/api/v1/auth/logout
GET http://localhost:3000/api/v1/auth/me

# Public
GET http://localhost:3000/api/v1/public/recipes
GET http://localhost:3000/api/v1/public/recipes/:id
GET http://localhost:3000/api/v1/public/recipes/:id/reviews
GET http://localhost:3000/api/v1/public/categories
GET http://localhost:3000/api/v1/public/categories/:id
GET http://localhost:3000/api/v1/public/tags
GET http://localhost:3000/api/v1/public/tags/:id
GET http://localhost:3000/api/v1/public/chefs/:id
GET http://localhost:3000/api/v1/public/chefs/:id/followers
GET http://localhost:3000/api/v1/public/chefs/:id/following

# User
GET http://localhost:3000/api/v1/user/me
PATCH http://localhost:3000/api/v1/user/me
GET http://localhost:3000/api/v1/user/favorites
POST http://localhost:3000/api/v1/user/recipes/:id/favorite
DELETE http://localhost:3000/api/v1/user/recipes/:id/favorite
POST http://localhost:3000/api/v1/user/chefs/:id/follow
POST http://localhost:3000/api/v1/user/recipes/:id/reviews
POST http://localhost:3000/api/v1/user/recipes/:id/reviews/:parentId/replies
DELETE http://localhost:3000/api/v1/user/recipes/:id/reviews/:reviewId
POST http://localhost:3000/api/v1/user/recipes/:id/report

# Member
GET http://localhost:3000/api/v1/member/recipes
POST http://localhost:3000/api/v1/member/recipes
PATCH http://localhost:3000/api/v1/member/recipes/:id
DELETE http://localhost:3000/api/v1/member/recipes/:id

# Admin
GET http://localhost:3000/api/v1/admin/users
PATCH http://localhost:3000/api/v1/admin/users/:id/role
POST http://localhost:3000/api/v1/admin/categories
PATCH http://localhost:3000/api/v1/admin/categories/:id
DELETE http://localhost:3000/api/v1/admin/categories/:id
POST http://localhost:3000/api/v1/admin/tags
PATCH http://localhost:3000/api/v1/admin/tags/:id
DELETE http://localhost:3000/api/v1/admin/tags/:id
GET http://localhost:3000/api/v1/admin/recipes
GET http://localhost:3000/api/v1/admin/recipes/:id
PATCH http://localhost:3000/api/v1/admin/recipes/:id
PATCH http://localhost:3000/api/v1/admin/recipes/:id/status
DELETE http://localhost:3000/api/v1/admin/recipes/:id
DELETE http://localhost:3000/api/v1/admin/reviews/:id
GET http://localhost:3000/api/v1/admin/moderation
PATCH http://localhost:3000/api/v1/admin/moderation/:id

# File
POST http://localhost:3000/api/v1/file/user
DELETE http://localhost:3000/api/v1/file/user
POST http://localhost:3000/api/v1/file/food
POST http://localhost:3000/api/v1/file/food/:recipeId
DELETE http://localhost:3000/api/v1/file/food/:recipeId
GET http://localhost:3000/api/v1/file/meta/:id
GET http://localhost:3000/api/v1/file/id/:id
GET http://localhost:3000/api/v1/file/users/:filename
GET http://localhost:3000/api/v1/file/foods/:filename
