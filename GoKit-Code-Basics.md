GoKit lets you code your tweens in quite a few different ways to provide maximum flexibility. In this wiki we will show some examples of a few of the different coding styles so that you can decide which one works best for you. The examples will cover two common situations: tweening an object to a new position and tweening the scale and rotation of an object simultaneously.


## Tweening an object to a new position

### Using Extension Methods

    someTransform.positionTo( 4f, new Vector3( 10, 10, 10 ) );


### Using the Go object and Method Chaining

    Go.to( someTransform, 4f, new TweenConfig().position( new Vector3( 10, 10, 10 ) ) );


### Using an Object Orientated Approach

    var config = new TweenConfig();
    config.position( new Vector3( 10, 10, 10 ) );

    var tween = new Tween( someTransform, 4f, config );




## Tweening the scale and rotation of an object simultaneously

### Using Extension Methods

Extension methods do not cover this scenario. They are only useful in the case of when you want to tween a single property on an object.


### Using the Go object and Method Chaining

    Go.to( someTransform, 4f, new TweenConfig().position( new Vector3( 10, 10, 10 ) ).scale( 3f ) );


### Using an Object Orientated Approach

    var config = new TweenConfig();
    config.position( new Vector3( 10, 10, 10 ) );
    config.scale( 3f );

    var tween = new Tween( someTransform, 4f, config );