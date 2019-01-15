**work in progress**

## Description
Shows a number that can be animated in various ways.

## Example
[Video](https://phaserjs.slack.com/messages/CFBQY7DEV/)


### Including in a Vue file
`<FloatIndicatorComponent :ref="floatindicator" :options="optionsFloatIndicator" />`



### Options object
**Example**
```
{
  name: 'Block',
  objectName: 'blockNamePlate',
  offset: {
    x: 0,
    y: 68,
  },
  theme: {
    color: '#ff0000',
    fontSize: '32px',
    fontWeight: 'bold',
    textShadow: '1px 1px 2px #000000, -1px -1px 2px #000000, 1px -1px 2px #000000, -1px 1px 2px #000000'
  },
  floatIndicators: {
    alignment: 'center',
    lifeSpan: 1500,
  },
}
```



### Object properties

#### name
Display name of component.

#### objectName
Name of component.

#### offset
Object housing x and y positions that offset from the owner.

{Number} **offset.x**
> Horizontal offset from the owner.

{Number} **offset.y**
> Vertical offset from the owner.

#### animation
Animation settings of the component.

#### theme
Theme settings of the component.

#### floatIndicators
Component specific options.

{String} [**alignment**='center']
> Alignment of the text in component.

{Number} [**lifespan**=1500]
> How long, in ms, the indicator is visible until it is removed.

### Hooking the component to an object from the vue app
While in the create or some process of Phaser.io

`window.PVC.$refs.floatindicator.setOwner(block);`



### Methods

#### add(indicator)
{Indicator} **indicator**
> Adds an indicator to be shown.

`window.PVC.$refs.floatindicator.add({ value: -Math.floor(Math.random() * 10) });`

#### remove(index)
{Number} **index**
> Index of indicator to be removed.

`window.PVC.$refs.floatindicator.remove(0);`



### Events

#### onadd
Event that is fired when an indicator is added.

#### onremove
Event that is fired when an indicator is removed.