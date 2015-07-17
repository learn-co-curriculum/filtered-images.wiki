##Lab Review

### Working with ``NSOperationQueue``

* Read through the instructions, briefly describe what the application is intended to do.  
  
* Run the app, the ``vignetterTapped:`` method is the only one hooked up right now (provided to the student).  Tap the appropriate button and show them how SLOWWWW it is.  In tapping the ``Vignette`` button, it holds up the ENTIRE app, we're held up until the ``vignetterTapped:`` method is done doing what it is intended to do.  
 * **ASK THE STUDENTS WHY THEY THINK THAT IS?:** _We are running this method on the main thread and it's a heavy operation, it's holding everything up.  It belongs on a background thread._    
 * **WHAT IS THE SOLUTION?:** _In order to make apps snappy and not have this effect above, we need to offload as much unnecessary work to the background (which in this case is filtering this image) as possible. We will work with_ ``NSOperationQueue`` _and implement the_ ``addOperationWithBlock:`` _method on_ ``NSOperationQueue``.  
 * **FIRST ITERATION WITH THE STUDENTS:** _Create a_ ``NSOperationQueue`` _object and use the_ ``addOperationWithBlock:`` _on the_ ``NSOperationQueue`` _object.  This method adds a single block to the receiver by first wrapping it in an operation object which is the only item that could be added to the_ ``NSOperationQueue``.  
 * **WHAT IS A NSOperationQueue?** ``NSOperationQueue`` _is a class which regulates the execution of a set of_ ``NSOperation`` _objects.  After being added to a queue, an operation remains in that queue until it is explicitly canceled or finishes executing its task.  Operations are organized according to priority levels and dependencies and are executed accordingly._  
 * **WHAT IS A NSOperation CLASS?** _The_ ``NSOperation`` _class is an abstract class (abstract meaning you wouldn't use the class directly but instead would subclass it) you use to encapsulate the code and data associated with a single task.  An operation object is a single-shot object, it execute its task once and cannot be used to execute it again.  You typically execute operations by adding them to a_ ``NSOperationQueue``.  _In our first iteration, we won't be subclassing_ ``NSOperation``_, instead we will be utilizing the_ ``addOperationWithBlock`` _method._

* This is what's provided to the student:  
```obj-c
- (IBAction)vignetterTapped:(id)sender {
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"]; // (1)
    UIImage *filtered = [nonFiltered imageWithFilter:UIImageFilterTypeVignette]; // (2)
    self.imageView.image = filtered; // (3)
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

    NSOperationQueue *operationQueue = [[NSOperationQueue alloc] init]; //1
    
    [operationQueue addOperationWithBlock:^{ //2
        
        UIImage *filtered = [nonFiltered imageWithFilter: UIImageFilterTypeVignette];
    
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{ //3
            
            self.imageView.image = filtered;
        }];
    }];
}
```  

**(1)** Create the ``NSOperationQueue`` object.  This object will regulate the concurrent execution of operations.  It acts as a priority queue where operations are roughly executed in a first-in-first-out manner with higher-priority ones going first in front of the lower-priority ones.  Instead of creating a ``NSOperation`` object and adding it to this just made ``NSOperationQueue`` object, we will execute the ``addOperationWithBlock:`` method on our ``NSOperationQueue`` object.  The ``NSQualityOfService`` property on ``NSOperationQueue`` defaults to ``NSOperationQualityOfServiceBackground``.  Background QualityOfService will run in the most efficient manner while giving the most deference to higher QualityOfService work.  In general, the user is unaware that this work is even happening.
  
  
**(2)** Calling the ``addOperationWithBlock:`` method, whereas the argument to this method takes in a block that doesn't return anything and doesn't have any parameters.  Here is where we perform the filter on our image as it will add this particular operation TO the ``NSOperationQueue`` object above.  THIS is running on the background thread.  
  
  
**(3)** Now that we performed the filter process on a different thread we want to update our ``UIImageView`` with this filtered image.  We do so by performing this change back on the main thread calling on the ``addOperationWithBlock:`` method on the ``mainQueue``.  In this block of code is where we change the ``self.imageView.image`` to equal the ``filtered`` image.  
  

##MBProgressHud implementation
* Working with ``MBProgressHUD``, this is the same solution above (only difference is the ``MBProgressHUD`` cocoapod).  
```obj-c
- (IBAction)vignetterTapped:(id)sender {
    
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"];
    
    NSOperationQueue *operationQueue = [[NSOperationQueue alloc] init];
    
    [MBProgressHUD showHUDAddedTo:self.view animated:YES]; // ONLY CHANGE FROM BEFORE
 
    [operationQueue addOperationWithBlock:^{
        
        UIImage *filtered = [nonFiltered imageWithFilter: UIImageFilterTypeVignette];
        
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{
            
            [MBProgressHUD hideHUDForView:self.view animated:YES]; // ONLY CHANGE FROM BEFORE

            self.imageView.image = filtered;
        }];
    }];
}
```  
  
##FINISHED PRODUCT (ALL THE CODE):##
```obj-c
#import "FISViewController.h"
#import <UIImage+Filters.h>
#import <MBProgressHUD.h>

@interface FISViewController ()
@property (strong, nonatomic) IBOutlet UIImageView *imageView;
- (IBAction)vignetterTapped:(id)sender;
- (IBAction)sepiaTapped:(id)sender;
- (IBAction)invertedTapped:(id)sender;

@end

@implementation FISViewController

- (void)viewDidLoad {
    
    [super viewDidLoad];
    self.imageView.image = [UIImage imageNamed:@"Mickey.jpg"];
}

- (void)applyFilterToImageUsingFilterType:(UIImageFilterType)type {
    
    UIImage *nonFiltered = [UIImage imageNamed:@"Mickey.jpg"];
    
    NSOperationQueue *operationQueue = [[NSOperationQueue alloc] init];
    
    [MBProgressHUD showHUDAddedTo:self.view animated:YES];
    
    [operationQueue addOperationWithBlock:^{
        
        UIImage *filtered = [nonFiltered imageWithFilter:type];
        
        [[NSOperationQueue mainQueue] addOperationWithBlock:^{
            
            [MBProgressHUD hideHUDForView:self.view animated:YES];
            
            self.imageView.image = filtered;
        }];
    }];
}

- (IBAction)vignetterTapped:(id)sender {
    
    [self applyFilterToImageUsingFilterType:UIImageFilterTypeVignette];
}

- (IBAction)sepiaTapped:(id)sender {
    
    [self applyFilterToImageUsingFilterType:UIImageFilterTypeSepia];
}

- (IBAction)invertedTapped:(id)sender {
    
    [self applyFilterToImageUsingFilterType:UIImageFilterTypeColorInvert];
}


@end
```