# List of Basic Building Blocks Used in the Magical Grid

## Project Set-up
1. Add a .gitignore file
2. Create a project workspace so I can add in a playground.  Since I'm not using storyboards, the playground is a great place to view my progress without having to build and run repeatedly.
3. Remove the boilerplate code that won't be needed.
4. Add the project to GitHub.

## UIKit
1. Creating a UIView (redView initially) and adding it as a subView.
2. Used `.layer.borderColor` + `.layer.borderWidth` to created a border for each box.  `.layer.borderColor` requireds `cgColor`
3. Use a gestureRecognizer to handle panning.
4. Animated the touched boxes with `UIView.animate`.

## Programming
1. Use a for in loop to quickly created more UIViews (redViews), then modify the x, y coordinate to position them. In this app - I made a horizontal row of boxes.
2. Embed the for loop into another for loop to even more boxes and position them.  Used to create more rows and stack them horizontally - the grid.
3. Another for in loop to determine the location of the touched subview (colored box) -> [Commit](https://github.com/endodoug/MagicalGrid/commit/461706e23ac625b9df400c6c69b45d0157ff5399)
4. **[HashMap]** Create a dictionary and fill it with key: value pairs. In this case, the value is a UIView (colored boxes). I filled the dictionary in the same loop created in #2 above.  -> [Commit](https://github.com/endodoug/MagicalGrid/commit/e3df288031489841c38f8a2167cf48da71c7289e)
5. **[HashMap]** Use the dictionary created in #4 to determine the touched UIViews (colored boxes).  This is much more efficient because we are not looping through all the subViews.

## Refactoring
1. Changed `redView` to `boxView` since the boxes were changed to random colors.
2. Used a guard for the `boxView` in the `handlePan` function to remove the forced unwrap.

## GitHubbing
1. Commit often.
2. Use a branch when implementing new features.