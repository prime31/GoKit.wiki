This section houses anything that may seem a bit odd such (fringe cases) that we just haven't yet decided what to do with (if anything).


### Completion handlers for Tweens in a TweenFlow
This one is a bit tricky to explain. When there are Tweens inside a TweenFlow that is set to have more than 1 iteration it is possible that the onComplete handler of the final Tween inside the TweenFlow will not fire until the entire TweenFlow completes. The reason this occurs is that the TweenFlow is trying to keep animations as smooth as possible so it always uses deltaTime for its step increments and it could "step over" the case where elapsedTime is exactly equal to the inner Tweens duration.

As an example, lets say we have a TweenFlow with 3 Tweens in it that ends up with a duration of 4 seconds and has 2 iterations. If the current elapsed time is at 3.99s then the next iteration will push it over 4 causing the TweenFlow to move on to its second iteration. Lets assume the next deltaTime is 0.1s. This "wraps" the elapsed time back to 0.09s therefore skipping the completed step of the 3rd Tween in the TweenFlow. The possible solutions are:

1. when a wrap occurs clamp the elapsedTime to the full duration (4s in our example) for the current step
2. do nothing and let things happen as they do currently
3. remove support for onComplete handlers inside TweenFlows (not sure how useful they will be at this point)

Option 1 will cause animations to not be as smooth as they could be so it doesn't seem like a good solution. Option 2 leaves things in the current state which *may* cause some people confusion if they find the fringe case without having read this. Option 3 feels a bit heavy handed but begs the question: are onComplete handlers useful and required for TweenFlows?
