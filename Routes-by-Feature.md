# F0: User Auth
### Frontend
 - `/home`: splash page with login / signup modal
### API
- `POST /api/session`? : existing user login
- `POST /api/users`: new user registration
- `GET /api/users/logout`?: logout
# F1: Boards
### Frontend
 - `/boards` - logged-in users dashboard to their boards
### API
 - `GET /api/boards` - grid layout of boards
 - `POST /api/boards` - new board
 - `PUT /api/boards/:board_id` - edit board
 - `DELETE /api/boards/:board_id` - delete board
# F2: Lists & Cards
### Frontend
 - `/boards/:board_id` - lists & cards for a single board
### API
 - `GET /api/boards/:board_id` - collection of lists in a single board
 - `POST /api/boards/:board_id/lists` - create a new list
 - `PUT /api/lists/:list_id` -  edit a list title
 - `DELETE /api/lists/:list_id` - delete list

 - `GET /api/boards/:board_id` - collection of cards in a single list
 - `POST /api/lists/:list_id/cards` - create a new card
 - `PUT /api/cards/:card_id` - edit card
 - `DELETE /api/cards/:card_id` - delete card
# F3: Sharing Boards
### Frontend

### API

# F4: Comments
### Frontend

### API

# Bonus 1: Board Settings
### Frontend

### API

# Bonus 2: Board Templates
### Frontend

### API
