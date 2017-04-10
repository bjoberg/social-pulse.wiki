## Performance Requirements
Our plan to improve performance is to use open-source technologies that will permit us to improve user interaction and response time for the user. Our key focus is to ensure that our back end services communicate well with the front end while still delivering requests in a timely fashion. Our user interface will be designed in a way where users can easily familiarize themselves on how to use the website without a deep learning curve associated with it. Our back end services will provide directly relevant information that is necessary to accomplish the requests at hand. As the complexity of Pulse increases, performance will be more a challenge that we will face. We’ve carefully selected these technologies to ensure that they all play well and provide the best experience for the user whenever possible when posting to social media, requesting details of their posts, etc. 
Therefore, our  plan entails:
1. Using popular, relevant and effective technologies in the open-source community to effectively deploy our JS.
2. Ensure all the technologies work together to provide a fast and useful solution.
3. Provide secure communication from our platform to the social media accounts without compromising performance.
4. Minimize HTTP requests
5. Compression (if necessary)
6. “Linting” code to “minify” resources
7. Optimize resources (optimizing image use, effective use of CSS, etc)
8. Caching? (stretch goal)

## API References
At the root level our application will depend on the API’s provided by social media companies. For our preliminary goal, these API’s include: Facebook, 500px, and Flickr. As our application grows so will our API usage, which will directly correlate with the social platforms we integrate. 

## Version Control
Github -- Although it might sound weird to put this as a dependency, however, if Github suddenly deleted all our code, we would have a hard time figuring out how to merge all our working copies and branches into one version.

## Continuous Integration
[Travis-CI](https://travis-ci.org/bjoberg/social-pulse) -- We will use Travis-CI to automate our tests in multiple different environments to make sure the application is ready for production.
