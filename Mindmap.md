# [Project Kickoff mind map](https://my.mindnode.com/eT38DRzyxz8zwvwfHWAfZkxDWP9TNbBboMxMN6Dy#828.8,49.6,1)


## Options how to proceed

### Use existing code as a basis

- AribaWeb

- getobjects

	[getobjects.org](http://getobjects.org)
	
	[https://code.google.com/archive/p/getobjects/source/default/source](https://code.google.com/archive/p/getobjects/source/default/source)

	- LGPL license with two authors

- WebObjects itself

	- requires IP clearance from Apple

	- Approach Apple through Apache foundation

		- Andrus wants to ask around inside Apache Foundation for options

	- Possibility of merging WO with Wonder

- TreasureBoat

	- closed dev process, gatekeeping problem, license problem

### Start from scratch

### Test-Driven

- Start by writing tests against WebObjects, then reimplement

## Naming

### Project needs a cool name

### Should the name express the WO familiarity?

### Name should provide a new two-letter prefix for class names

## API Changes

### Change Reasons

- Legal

	- If the API is changed, it becomes even more unlikely to be subject of IP copyright claims

- Technical

	- Places which pass NSDictionaries around could use modernization

		- DirectAction

			- value map could be better, with values already validated and converted to expected types in a general way

	- Get rid of NS collection classes

	- Make use of newer Java APIs like Function, Stream, Optional

		- keep old API if possible, but deprecate and encourage modernization

	- Decoupling components and separation of concerns might impose more breaking changes

	- Drop unused APIs

		- WOWebService

### Keep changes limited to encourage adoption

## New Features

## Tooling

### Work towards becoming IDE agnostic

## Documentation

### Migration Guides

- What to do about EOF

	- Cayenne and what it can’t do

- From WO to FutureWO

