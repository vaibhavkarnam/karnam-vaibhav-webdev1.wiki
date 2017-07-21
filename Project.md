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
1. Registered User 1. Can search for movies, view details, plot, cast, crew, summary, trailers
                   2. comment on the movie
                   3. like or dislike the movie.
                   4. follow or unfollow users
2. Critic 1. view movie details, summary
          2. review the movie
          3. follow or unfollow critics
3. Unregistered User - Can search for movies, view details, plot, cast, crew, summary, trailers
4. Admin 1. Add or Remove user/critic
         2. add or remove comment
         3. add or remove review
         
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
1. Registered User 1. search movies/ view details, plot, cast, summary
                   2. Comment on movies
                   3. Like/Unlike Movies

2. Critic          1. search movies/ view details, plot, cast, summary
                   2. Review movies
3. Unregistered User 1. search movies/ view details, plot, cast, summary
4. Admin           2. add/ remove comment
                   3. add/remove review

Domain Object to Domain Object Relations
1. Movie 1. searched/viewed by users
         2. comment/ reviewed by users
         
2. User 1. search/view movies
        2. comment/ review movie

3. Review 1. liked/unliked by users
          2. written by critics
          3. viewed by users