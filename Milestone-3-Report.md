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

## When an image is not found we should fetch an alternative
Some products on the BC liquor site do not have corresponding images. This is a problem because a user would like to be able to know what to look for when they go to the store. Therefore, the app should fetch an alternative image from the web to show the user instead. [Issue](https://github.com/RcrossF/BCLiquorBot/issues/2).

### Implementation
Implementing this ended up being more difficult than I thought it would be. All the changes for this PR can be found [here](https://github.com/RcrossF/BCLiquorBot/pull/11/files). Getting initial code that fetched an image from the web was not trivial as many websites like google images make it very difficult to scrape their pages. This was somewhat simplified as the image did not need to be downloaded for the app, but rather a url to a suitable image had to be fetched from the page. Ultimately, I chose to use Bing images as it had an easier website to scrape. Essentially, the relevant code first makes an HTTPS request to Bing images searching for the product we want an image for then uses beautiful soup (a python library) to parse the response from our request and find the first image the has "Image result for" in its alt text (this was found to be the first image shown for a search through some testing). 

Another issue that arose was getting the relevant code to run. It was within an if statement that was supposedly checking if an image existed (shown below). However, the request in question was always returning a 301 error (permanently moved). After some investigation this was found to be the case since the request was requesting from the HTTP version of the web page and not the HTTPS. After a simple fix to the URL the code found the alternative images perfectly. 

```
if not requests.head(image, verify=False, timeout=2).ok:
    ...
    relevant code
    ...
```

The third but somewhat tiny issue with the implementation of this PR was adding beautiful soup as a dependency in AWS lambda. This was done by adding beautiful soup as a layer to the lambda application. I did so by following this [tutorial](https://www.gcptutorials.com/article/how-to-use-requests-module-in-aws-lambda) but obviously using beautiful soup instead of requests. 

### Tests
To test this change I first ran queries to the liquor bot until I found a query that did not have an image in the results. After that, I uploaded my code to AWS and ran the liquor bot again. This time, it returned an image that it found from the web instead of 'image not found'. For images of the testing please see the relevant [PR](https://github.com/RcrossF/BCLiquorBot/pull/11). Testing throughout the implementation was also done using log statements in the code so I could see what went wrong. 

## Better handling of empty search results 
When a user would perform a search that had no results, the app just showed an empty top 5 result list. The issue with this is that users may think the app is not working properly and could not complete the search which would cause low user satisfaction. There should be a message that informs the user that their search was too narrow and that they will need to retry with a modified search to obtain any results. [Issue](https://github.com/RcrossF/BCLiquorBot/issues/5)

### Implementation
The first step in implementing this bug fix was to create a new environment variable and add it to the AWS. This environment variable was named RETURN_NO_RESULTS its value was set to be {"type":"context","elements": [{"type": "mrkdwn","text": "Sorry, there are no results that match your search :( Please try again with a modified search!"}]}. It is used to create a context block containing the empty results message in the Slack API. Next, the code had to be changed in the Liquorbot-searchDB lambda function to use this new variable and have it printed on the user's screen on Slack. To do this a boolean was created and was used as a check for whether there are any listings that resulted from the search, if there were not any then an instance of RETURN_NO_RESULTS was created and added as a block to the return modal. 

The largest issue faced when implementing this bug fix was the difficulty in understanding how to create a new block for the Slack API without any errors. Originally, I was trying to update it within two different pre-existing environment variables, MODAL_DRINK_CARD_TEMPLATE and RETURN_MODAL_TEMPLATE, by replacing text portions of these variables with the empty search result message but this led to many errors. In the end, it was found to be significantly easier to create a new context block environment variable that's only purpose is to be a response message when there are no results. This will also make it easier for developers in the future if this application expands since now any change to the message only has to be done in the one spot where the environment variable is initialized even if it is used across many files. 

### Tests
To test this change I first ran queries to the liquor bot until I found a query that did not have any results to be used for future tests. I uploaded my code changes to the Liquorbot-searchDB lambda function in AWS and ran the same liquor bot search again. This had to be repeated multiple times to fix issues with my code changes but finally, it returned a message informing the user that there were no results within their search query and to retry with a different search. Here are some images that were taken during testing and they are also included in the relevant [PR](https://github.com/RcrossF/BCLiquorBot/pull/12).

The original search used that produced no results: 
![IMG_5979](https://user-images.githubusercontent.com/63467867/163895030-48382dcf-0e1e-47c7-a1ab-bddb70710995.PNG)

The original response message from this search: 
![IMG_5978](https://user-images.githubusercontent.com/63467867/163895040-51d9d054-ea62-404a-a608-a2d535e81dc0.jpg)

The friendly response message after the bug fix from this search: 
![IMG_5980](https://user-images.githubusercontent.com/63467867/163895052-0d92f760-4dbc-4504-9ad7-3ccaf93e90f0.jpg)

# Work Report
Full details can be found in Menu -> Activity [here](https://github.com/RcrossF/BCLiquorBot/projects/1). Work outside of that is documented here: \
All - Setup application on AWS - 1h \
Finn - Work on PR, testing - 3h \
Finn - Work on wiki - 30m \
Owen - Work on PR, testing, figuring out how to use AWS - 6h \
Owen - Work on wiki - 30m \
Michelle - Familiarize with AWS and slack API, work on PR, and testing - 2.5h \
Michelle - Work on wiki - 30 min