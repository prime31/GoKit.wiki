TweenChains allow you to take as many AbstractTweens (that includes Tweens, other TweenChains and TweenFlows) as you want and chain them all together. When the first completes, the second starts. And on and on until the chain is complete. You can add delays in between any items as well. Lets have a look at an example that moves an object to a particular position, waits 2 seconds than scales the object. It is important to note that TweenChains and TweenFlows start in the paused state so we call play to get it started.

    var moveTween = new Tween( someTransform, 3f, new TweenConfig().position( new Vector3( 5, 5, 5 ) ) );
    var scaleTween = new Tween( someTransform, 3f, new TweenConfig().scale( 4f ) );

    var chain = new TweenChain();
    chain.append( moveTween ).appendDelay( 2f ).append( scaleTween );
    chain.play();