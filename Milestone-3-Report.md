# Introduction
BCLiquorBot is a serverless app built for slack that finds the best value drinks from BC liquor stores. It supports search terms, price filtering, and store stock information. See the following demo.
![Animation](https://user-images.githubusercontent.com/16991582/163689647-1f4abef0-9985-43c3-b9ee-814eb4c8c6a7.gif)

# Bugs/Features
## Slow performance
The app performed very slowly. Searches would take a measured average of 8s to complete. This is annoying, and if the wait time can be brought under 3s then user searches can be returned in the same modal that they initiated the search in instead of having the result be a message. This is a limitation of slack's `trigger_id`s which are used for handling users' interactions with the app [expiring after 3s](https://api.slack.com/surfaces/modals/using).

### Implementation
There was some low hanging fruit on this one. The app checks each image's URL to make sure it's live before returning a result. It was fetching the entire image which is ridiculously slow and unneeded. To fix this the `requests.get` call was replaced with `requests.head` and moved to the cache function where an extra few seconds don't matter. In the unlikely case an image goes down the cache updates every 2 hours so it's unlikely the user notices such an occurrence. 

Next we just didn't store anything over $100 as there's no way these would make the top 5 results and therefore were not needed. This sped up database reads as there was less to iterate over both on the database's side and the app's. 

### Tests
The app's speed on a standardized search was measured before and after the changes were implemented. Before the results came back in ~8s and now they take ~4s. This isn't under 3 like we hoped but is still a 50% improvement. The order and details of results was also checked before and after to make sure no unwanted changes were made. More detail and screenshots can be seen in the PR [here](https://github.com/RcrossF/BCLiquorBot/pull/9#issuecomment-1100742949)


# Work Report
Full details can be found in Menu -> Activity [here](https://github.com/RcrossF/BCLiquorBot/projects/1). Work outside of that is documented here:
All - Setup application on AWS - 1h
Finn - Work on PR, testing - 3h
Finn - Work on wiki - 30m