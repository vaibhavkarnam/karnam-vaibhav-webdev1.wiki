The Project is a Movie Review application where the users can search for movies, view movie details, view trailers, cast of the movie, plots, write comments, follow/unfollow movies and like/ unlike the movies. The registered users can review the movies and critics can review the movie. The registered users of the application can also follow or unfollow other users while the unregistered users can only view the movies.

Domain Objects
1. Movie
2. Users
3. Reviews
4. Likes

Users
1.Registered User
2.Critic
3.Unregistered User
4.Admin

User Goals
1. Registered User - Can search for movies, view details, plot, cast, crew, summary, trailers
                   - comment on the movie
                   - like or dislike the movie.
                   - follow or unfollow users
2. Critic - view movie details, summary
          - review the movie
          - follow or unfollow critics
3. Unregistered User - Can search for movies, view details, plot, cast, crew, summary, trailers
4. Admin - Add or Remove user/critic
         - add or remove comment
         - add or remove review
         
User to User Relations
Registered User
1. Follow/ Unfollow users
2. Follow/ Unfollow critics

Critic
1.Follow/ Unfollow critics
2.Follow/ Unfollow Users

Admin
1. Add or Remove Users
2. Add or Remove Critics

User to Domain Object Relations
1. Registered User - search movies/ view details, plot, cast, summary
                   - Comment on movies
                   - Like/Unlike Movies

2. Critic          - search movies/ view details, plot, cast, summary
                   - Review movies
3. Unregistered User - search movies/ view details, plot, cast, summary
4. Admin           - add/ remove comment
                   - add/remove review

Domain Object to Domain Object Relations
1. Movie - searched/viewed by users
         - comment/ reviewed by users
         
2. User - search/view movies
        - comment/ review movie

3. Review - liked/unliked by users
          - written by critics
          - viewed by users