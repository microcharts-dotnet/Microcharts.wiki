# BarChart

![Bar Chart](https://github.com/dotnet-ad/Microcharts/blob/main/Documentation/images/Bar.png)

## Usage

```csharp
var chart = new BarChart { Entries = entries };
```

## Properties

### BarAreaAlpha (byte)

Gets or sets the bar background area alpha.

### Inherited from base

#### IsAnimated (bool)

Gets or sets a value indicating whether chart is animated when entries change.

#### AnimationDuration (TimeSpan)

Gets or sets the duration of the animation.

#### AnimationProgress (float)

Gets or sets the animation progress.

#### LabelTextSize (float)

Gets or sets the text size of the labels.

#### Typeface (SKTypeface)

Gets or sets the font.

#### BackgroundColor (SKColor)

Gets or sets the color of the chart background.

#### LabelColor (SKColor)

Gets or sets the color of the labels.

#### MinValue (float)

Gets or sets the minimum value from entries. If not defined, it will be the minimum between zero and the minimal entry value.

#### MaxValue (float)

Gets or sets the maximum value from entries. If not defined, it will be the maximum between zero and the maximum entry value.

#### Margin (float)

Gets or sets the global margin.