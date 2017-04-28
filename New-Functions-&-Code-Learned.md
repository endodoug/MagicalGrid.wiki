## Random Color Constructor
Simple function for generating a random color. `drand48()` returns a random number as a double, so it needs to be cast as a CGFloat to work with UIColor

    func randomColor() -> UIColor {
      let red = CGFloat(drand48())
      let blue = CGFloat(drand48())
      let green = CGFloat(drand48())
      return UIColor(displayP3Red: red, green: green, blue: blue, alpha: 1)
     } 