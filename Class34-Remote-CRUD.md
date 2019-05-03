Today's reading was pretty sparse, it was a small section from the Redux tutorial, creating Reddit.  

I learned a little about "cross-fetch" which, looks a lot like the Repository Design Pattern, we used this for the Services we created ASYNC INN in .NET.  It creates a library of functions that call actions based on the reducers in the Store.  This makes everything more modular and re-usable, which is nice, because now the action isn't dependant on the reducer.  You can replace the reducer without having to re-write your action creator. Neat!

From the reading:

`    export function selectSubreddit(subreddit) {
     return {
      type: SELECT_SUBREDDIT,
      subreddit
      }
    }

    export function invalidateSubreddit(subreddit) {
    return {
      type: INVALIDATE_SUBREDDIT,
      subreddit
      }
    }

    function requestPosts(subreddit) {
      return {
       type: REQUEST_POSTS,
       subreddit
       }
    }

    function receivePosts(subreddit, json) {
     return {
       type: RECEIVE_POSTS,
       subreddit,
       posts: json.data.children.map(child => child.data),
       receivedAt: Date.now()
       }
    }

    function fetchPosts(subreddit) {
      return dispatch => {
        dispatch(requestPosts(subreddit))
        return fetch(`https://www.reddit.com/r/${subreddit}.json`)
         .then(response => response.json())
         .then(json => dispatch(receivePosts(subreddit, json)))
        }
    }

     function shouldFetchPosts(state, subreddit) {
       const posts = state.postsBySubreddit[subreddit]
       if (!posts) {
         return true
       } else if (posts.isFetching) {
         return false
       } else {
         return posts.didInvalidate
      }
    }

    export function fetchPostsIfNeeded(subreddit) {
      return (dispatch, getState) => {
        if (shouldFetchPosts(getState(), subreddit)) {
          return dispatch(fetchPosts(subreddit))
        }
      }
    }
`

GitHub Markdown sucks and apparently can't determine what is code.


 From Async Inn:

        namespace AsyncInn.Models.Services
        {
        public class HotelService : IHotel
        {
        private AsyncInnDbContext _context;

        public HotelService(AsyncInnDbContext context)
        {
            _context = context;
        }

        //Create hotel
        public async Task CreateHotel(Hotel hotel)
        {
            _context.Hotels.Add(hotel);
            await _context.SaveChangesAsync();
        }

        //Delete hotel
        public async Task DeleteHotel(int id)
        {
            Hotel hotel = await GetHotel(id);
            _context.Hotels.Remove(hotel);
            await _context.SaveChangesAsync();
        }

        //Get specific hotel
        public async Task<Hotel> GetHotel(int? id)
        {
            return await _context.Hotels.FirstOrDefaultAsync(x => x.ID == id);
        }

        //Get list of all hotels
        public async Task<List<Hotel>> GetHotels()
        {
            return await _context.Hotels.ToListAsync();
        }

        //Update a hotel
        public async Task UpdateHotel(Hotel hotel)
        {
            _context.Hotels.Update(hotel);
            await _context.SaveChangesAsync();
        }
       }
     }
