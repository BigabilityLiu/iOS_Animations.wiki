###延时操作
```swift
DispatchQueue.main.asyncAfter(deadline: DispatchTime.now() + .seconds(2), execute: {
        UIView.transition(with: self.animationContainerView, duration: 0.5, options: [.curveEaseOut,.transitionFlipFromLeft], animations: {
            newView.removeFromSuperview()
        }, completion: nil)
    })
```
