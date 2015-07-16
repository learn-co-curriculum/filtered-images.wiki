##Lab Review

### Working with ``NSOperationQueue`` in being able to apply three(3) filters to an image.

* Read through the instructions, briefly describe what the application is intended to do.  
  
* Run the app, the ``vignetterTapped:`` method is the only one hooked up right now (provided to the student).  Tap the appropriate button and show them how SLOWWWW it is.  In tapping the ``Vignette`` button, it holds up the ENTIRE app, we're held up until the ``vignetterTapped:`` method is done doing what it is intended to do.  
 * **ASK THE STUDENTS WHY THEY THINK THAT IS?:** _We are running this method on the main thread and it's a heavy operation, it's holding everything up.  It belongs on a background thread._    
 * **WHAT IS THE SOLUTION?:** _In order to make apps snappy and not have this effect above, we need to offload as much unnecessary work to the background (which in this case is filtering this image) as possible. We will work with_ ``NSOperationQueue`` _and implement the_ ``addOperationWithBlock:`` _method on_ ``NSOperationQueue``.  
  
* This is what's provided to the student:  
```obj-c
- (IBAction)vignetterTapped:(id)sender {
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"];                   // (1)
    UIImage *filtered = [nonFiltered imageWithFilter:UIImageFilterTypeVignette]; // (2)
    self.imageView.image = filtered;                                             // (3)
}
```  
**(1)** Leave this as the first item in the method.  We first want to get a hold of the unfiltered image.  
**(2)** This filtering process should be done on a background thread!  So lets do that (done below).  
**(3)** This changing of the image property on the ``UIImageView`` object should be done on the main thread (done below).  
 * **ASK THE STUDENTS HOW WE GO ABOUT ADDING THIS FILTERING PROCESS TO A BACKGROUND THREAD?  IN DOING SO, ASK THE STUDENTS IF WE SHOULD ALSO CHANGE THE VIEW'S IMAGE HERE ON THIS SAME BACKGROUND THREAD.** _We will offload the filtering method to the background and change the UI on the main thread._ **WHY?** _We do so to make the app snappy, as we originally saw when we first ran the app - it would hold up everything when everything was done on the main thread.  We only want to change the UI objects on our main thread and offload the heavy, unnecessary work to the background (such as making network requests, and filtering images)._  

The solution:  
```obj-c
- (IBAction)vignetterTapped:(id)sender {
    
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"];

    NSOperationQueue *myQueue = [[NSOperationQueue alloc] init]; //1
    
    [myQueue addOperationWithBlock:^{                            //2
        
        UIImage *filtered = [nonFiltered imageWithFilter: UIImageFilterTypeVignette];
    
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{   //3
            
            self.imageView.image = filtered;
        }];
    }];
}
```  

**(1)** Create the ``NSOperationQueue`` object.  This object will regulate the concurrent execution of operations.  It acts as a priority queue where operations are executed in a first-in-first-out manner.  Instead of creating a ``NSOperation`` object and adding it to this just made ``NSOperationQueue`` object, we will execute the ``addOperationWithBlock:`` method on our ``NSOperationQueue`` object.  
  
  
**(2)** Calling the ``addOperationWithBlock:`` method, whereas the argument to this method takes in a block that doesn't return anything and doesn't have any parameters.  Here is where we perform the filter on our image as it will add this particular operation TO the ``NSOperationQueue`` object above.  THIS is running on the background thread.  
  
  
**(3)** Now that we performed the filter process on a different thread we want to update our ``UIImageView`` with this filtered image.  We do so by performing this change back on the main thread calling on the ``addOperationWithBlock:`` method on the ``mainQueue``.  In this block of code is where we change the ``self.imageView.image`` to equal the ``filtered`` image.  
  

##MBProgressHud implementation
* Working with ``MBProgressHUD``, this is the same solution above (only difference is the ``MBProgressHUD`` cocoapod).  
```obj-c
- (IBAction)vignetterTapped:(id)sender {
    
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"];
    
    NSOperationQueue *myQueue = [[NSOperationQueue alloc] init];
    
    [MBProgressHUD showHUDAddedTo:self.view animated:YES];          // ONLY CHANGE FROM BEFORE
 
    [myQueue addOperationWithBlock:^{
        
        UIImage *filtered = [nonFiltered imageWithFilter: UIImageFilterTypeVignette];
        
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{
            
            [MBProgressHUD hideHUDForView:self.view animated:YES];  // ONLY CHANGE FROM BEFORE

            self.imageView.image = filtered;
        }];
    }];
}
``` 





 


  

[-- 7/10/15 Follow up notes from the iOS-0615 review.  SLOW DOWN!  Be more methodical with what you're reviewing.  Ask WHY?.  Let them try to answer the why relating to auto layout.  Also, set the timer label to be centered to the UIDatePicker (did not do that in the review).  Don't be afraid of a long review, if it's > an hour - have them take a break and then carry on.  In coming to the part regarding the SELECTOR, either go hard at it and go into detail what is going on there or don't (don't half-ass it). --]

* Go to storyboard, turn on size classes, fix the inferred size of the phone so we get somewhat of a feel of what we’re working with  
* Move stuff around to make it look somewhat of where it should end up (starting with just ``UIDatePicker`` (constrain that) then add in Time ``Label``, then lower ``View`` which serves as the grey lower half, start ``button``, and lastly the pause ``button``. 
* Show various ways of setting constraints, show them my favorite in the “Documents Outline”, where you can click and drag to the various views in that listing, setting up multiple ones at the same time    
* Date Picker has intrinsic size, height being 162 (we will NOT attempt to make constraints to conflict with that, we will pin the top, leading and trailing of view it’s in and work from that). See this [LINK](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/UIKitUICatalog/UIDatePicker.html#//apple_ref/doc/uid/TP40012857-UIDatePicker) for working with Autolayout and ``UIDatePicker``'s    * Using the TAI FIGHTER HERE WORKS!  Uncheck constrain to Margins.  Run it, constantly be running. Show them how this works.. Show another way they could to this using the Document Outline.  
* Drag a new label onto the view, Center the X and Center the Y to the superview - see below.  
* Constantly be running!  
* Setup the lower ``view`` to be gray and cover half the superview screen (see below for constraints)  
* Regarding the start ``button`` and pause ``button``, set their constraints using Center X and Center Y to the grey view.  
* SIZE to fit content is Command + “=“ Good at fixing label size/button size  
* Setup label to be hidden in IB  
* Drag over the properties of EVERYTHING in the view, as well as two IBActions for the Start and Pause button.  
* Run and run often.  Run after NSLogging within the buttons to make sure everything is hooked up and working!  
* do a quick review of the UIView animationwithduration they just learned in animation the alpha down to 0 of the date picker when they hit start, and bring the alpha back to 1.0 when they hit pause.

##Size Class for Horizontal
* Practice this using the size class, but these are the only options in changing the position: https://developer.apple.com/library/ios/recipes/xcode_help-IB_adaptive_sizes/chapters/ChangeViewPosition.html#//apple_ref/doc/uid/TP40014436-CH9-SW1  
* COMMAND + DELETE in highglintg certain views in the summary tab - A runtime object for an uninstalled constraint is still created. However, it is not included in the view hierarchy.  <— per apple docs, by doing this on all our views then we only want the label to appear in the center of the screen.  Also - if we want a new center x and Y, DISABLE just the x and y constrains that came over from the label before and ADD two new constrains for x and y in this particular view

##CONSTRAINTS TO USE

``DATE PICKER``  
Trailing —> Superview.trailing [0 const, 1 multiplier]  
Leading —> Superview.leading [0 const, 1 multiplier]  
Top —> Top LayoutGuid.Bottom [0 const, 1 multiplier]

``TIME LABEL``  
Center Y —> Superview.Center Y [0 const, 0.6 multiplier]  
FOR LANDSAPE: Center Y —> Superview.Centre Y [0 const, 1.0 multiplier]  
  
Center X —> Superview.CenterX [ 0 const, 1 multiplier]  
FOR LANDSCAPE: it remains the same ^^

``LOWER GRAY VIEW``  
Trailing —> Superview.trailing [ 0 const, 1 multiplier]  
Leading —> Superview.leading [0 const, 1 multiplier]  
Height —> Superview.height [0 const, 0.5 multiplier]  
Bottom —> Bottom Layout Guid.Top [0 const, 1 multiplier]

``START BUTTON IN LOWER GRAY VIEW``  
Center X —> Lower View.center X [ 0 const, 0.5 multipler]  
Center Y —> Lower View.center Y [ 0 const, 1 multiplier]

``PAUSE BUTTON IN LOWER GRAY VIEW``  
Center X —> Lower View.Center X [0 const, 1.5 multipler]  
Center Y —> Lower View.Center Y [0 const, 1 multipler]  
  
Regarding autolayout and date picker  

https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/UIKitUICatalog/UIDatePicker.html#//apple_ref/doc/uid/TP40012857-UIDatePicker




### In creating the ``FISTimer`` object class (per the instructions, it states "Your timer should be its own class.")
* Create the ``FISTimerProtocol`` which must conform to the ``<NSObject>`` protocol.  It will have one ``@required`` method to be implemented.  It will look like this (this can be placed in the ``FISTimer.h`` file, above the ``@interface`` section for the ``FISTimer`` class.

```obj-c
@protocol FISTimerProtocol <NSObject>

@required

-(void)didUpdateWithTimeInterval:(NSTimeInterval)interval;

@end
```

* Create four properties in our ``FISTimer`` class as such.   
-One being of type ``NSTimeInterval`` called timeRemaining.  ``NSTimeInterval`` is used to specify a time interval, in seconds. 
-Another property will be of type id which conforms to the ``FISTimerProtocol`` protocol which will we refer to as the delegate.   
-Create another property of type ``NSTimer``.  You use the ``NSTimer`` class to create timer objects or, more simply, timers. A timer waits until a certain time interval has elapsed and then fires, sending a specified message to a target object. For example, you could create an ``NSTimer`` object that sends a message to a window, telling it to update itself after a certain time interval.   
-Lastly, there is a ``BOOL`` property.   
**THINGS TO NOTE:** The ``NSTimer`` & ``BOOL`` properties are readonly in the **.h** file and are set to readwrite in the **.m** file.

**.h file properties:**
```obj-c
@property (nonatomic) NSTimeInterval timeRemaining;
@property (nonatomic, weak) id<FISTimerProtocol> delegate;
@property (strong, nonatomic, readonly) NSTimer *timer;
@property (nonatomic, readonly) BOOL paused;
```   

**.m file properties:**
```obj-c
@property (strong, nonatomic, readwrite) NSTimer *timer;
@property (nonatomic, readwrite) BOOL paused;
```

* Create four methods in our ``FISTimer`` class as such:
```obj-c
-(instancetype)initWithTimeRemaining:(NSTimeInterval)interval;
-(void)startCountdown;
-(void)cancelCountdown;
-(NSTimeInterval)pauseCountdown;
```

* Implementation of the ``FISTimer`` class:
```obj-c
@implementation FISTimer

-(instancetype)initWithTimeRemaining:(NSTimeInterval)interval {
    
    self = [super init];
    
    if (self) {
        _timeRemaining = interval;
    }
    
    return self;
}

-(void) updateTime {
    
    self.timeRemaining -= 1;
    
    if (self.timeRemaining == 0) {
        [self stopCountdown];
    }
    
    [self.delegate didUpdateWithTimeInterval:self.timeRemaining];
}

-(void)startCountdown {
    SEL updateTimeSelector = @selector(updateTime);
    self.timer = [NSTimer scheduledTimerWithTimeInterval:(NSTimeInterval)1 target:self selector:updateTimeSelector userInfo:nil repeats:YES];
    self.paused = NO;
}


-(void)stopCountdown {
    [self.timer invalidate];
    self.timer = nil;
}

-(NSTimeInterval)pauseCountdown {
    [self stopCountdown];
    self.paused = YES;
    return self.timeRemaining;
}

-(void)cancelCountdown {
    [self stopCountdown];
    self.paused = NO;
}

@end
```