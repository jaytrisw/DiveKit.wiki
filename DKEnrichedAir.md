# DKEnrichedAir

Object to perform calculations involving Enriched Air Nitrox or EANx.

``` swift
public class DKEnrichedAir
```

## Initializers

## init()

Initializes `DKEnrichedAir` and `DiveKit` objects with default values of `DiveKit.WaterType.saltWater` and `DiveKit.MeasurementUnit.imperial`

``` swift
public init()
```

> Since: 0.9

## init(with:)

Initializes a `DKEnrichedAir` object with a `DiveKit` object.

``` swift
public convenience init(with diveKit: DiveKit)
```

> Since: 0.9

## init(waterType:measurementUnit:)

Initializes `DKEnrichedAir` and `DiveKit` objects with values for `DiveKit.WaterType` and `DiveKit.MeasurementUnit`

``` swift
public convenience init(waterType: DiveKit.WaterType, measurementUnit: DiveKit.MeasurementUnit)
```

  - parameter waterType: `DiveKit.WaterType`

<!-- end list -->

  - parameter measurementUnit: `DiveKit.MeasurementUnit`

> Since: 0.9

## init(waterType:)

Initializes `DKEnrichedAir` and `DiveKit` objects with value for `DiveKit.WaterType` and default value of `DiveKit.MeasurementUnit.imperial`

``` swift
public convenience init(waterType: DiveKit.WaterType)
```

  - parameter waterType: `DiveKit.WaterType`

> Since: 0.9

## init(measurementUnit:)

Initializes `DKEnrichedAir` and `DiveKit` objects with value for `DiveKit.MeasurementUnit` and default value of `DiveKit.WaterType.saltWater`

``` swift
public convenience init(measurementUnit: DiveKit.MeasurementUnit)
```

  - parameter measurementUnit: `DiveKit.MeasurementUnit`

> Since: 0.9

## Methods

## maximumOperatingDepth(fractionOxygen:gas:accuracy:)

Calculates the maximum operating depth of a specified gas and maximum partial pressure of oxygen.

``` swift
public func maximumOperatingDepth(fractionOxygen: Double, gas: DKGas, accuracy: Int = 0) -> Double
```

  - parameter fractionOxygen: Double representing the maximum partial pressure of oxygen.

<!-- end list -->

  - parameter gas: `DKGas` representing the gas to be used for calculation.

<!-- end list -->

  - parameter accuracy: Integer representing the desired number of decimal places to return.

#### Definition

The maximum operating depth (MOD) of breathing gas is the depth below which the partial pressure of oxygen of the gas mix exceeds an acceptable limit. This limit is based on the risk of central nervous system oxygen toxicity, and is somewhat arbitrary, and varies depending on the diver training agency or Code of Practice, the level of underwater exertion planned and the planned duration of the dive, but is normally in the range of 1.2 to 1.6 bar.

#### Example

``` swift 
// Calculate MOD for EANx32 with imperial units in saltwater
let diveKit = DiveKit.init()
let enrichedAir = DKEnrichedAir.init(with: diveKit)
let gas = DKGas.enrichedAir(percentage: 32)
let mod = enrichedAir.maximumOperatingDepth(fractionOxygen: 1.4, gas: gas)
print(mod) // 111
```

> Since: 0.9

### Returns

Double representing the maximum operating depth for specified gas and maximum partial pressure of oxygen.

## equivalentAirDepth(depth:gas:accuracy:)

Calculates the equivalent air depth of a specified gas and maximum partial pressure of oxygen.

``` swift
public func equivalentAirDepth(depth: Double, gas: DKGas, accuracy: Int = 0) -> Double
```

  - parameter depth: Double representing the depth to be used for calculation.

<!-- end list -->

  - parameter gas: `DKGas` representing the gas to be used for calculation.

<!-- end list -->

  - parameter accuracy: Integer representing the desired number of decimal places to return.

#### Definition

Equivalent air depth (EAD) is a way of approximating the decompression requirements of breathing gas mixtures that contain nitrogen and oxygen in different proportions to those in air. The equivalent air depth, for a given gas and depth, is the depth of a dive when breathing air that would have the same partial pressure of nitrogen.

#### Example

``` swift
// Calculate EAD for EANx36 with imperial units in saltwater
let diveKit = DiveKit.init()
let enrichedAir = DKEnrichedAir.init(with: diveKit)
let gas = DKGas.enrichedAir(percentage: 36)
let ead = enrichedAir.equivalentAirDepth(depth: 89, gas: gas)
print(ead) // 66
```

> Since: 0.9

### Returns

Double representing the equivalent air depth for specified gas and depth.

## bestBlend(for:fractionOxygen:)

Calculates the best blend of nitrox, EANx, for a given fraction of oxygen and given depth.

``` swift
public func bestBlend(for depth: Double, fractionOxygen: Double) throws -> DKGas
```

  - parameter depth: Double presenting a depth.

<!-- end list -->

  - parameter fractionOxygen: Double representing the fraction of oxygen.

#### Definition

The "best blend" for the dive provides the maximum no-decompression time compatible with acceptable oxygen exposure. An acceptable maximum partial pressure of oxygen is selected based on depth and planned bottom time, and this value is used to calculate the oxygen content of the best mix for the dive.

#### Example

``` swift
let enrichedAir = DKEnrichedAir.init()
do {
let blend = try enrichedAir.bestBlend(for: 1.4, to: 100)
print(blend) // DKGas.enrichedAir(percentage: 35)
} catch {
print(error.localizedDescription)
// Handle potential error
}
```

> Since: 0.9

### Returns

`DKGas` representing the calculated best blend for the given dive.

## exceedsMaximumOperatingDepth(with:fractionOxygen:depth:)

Calculates if the specified blend of nitrox, EANx, exceed the maximum operating depth of specified depth and maximum partial pressure of oxygen.

``` swift
public func exceedsMaximumOperatingDepth(with gas: DKGas, fractionOxygen: Double, depth: Double) -> Bool
```

  - parameter fractionOxygen: Double prepresenting the fraction of oxygen.

<!-- end list -->

  - parameter depth: Double presenting a depth.

<!-- end list -->

  - parameter gas: `DKGas` representing the gas to be used for calculation.

#### Example

``` swift
let enrichedAir = DKEnrichedAir.init()
let gas = DKGas.enrichedAir(percentage: 36)
let exceedsMOD = enrichedAir.exceedsMaximumOperatingDepth(with: gas, fractionOxygen: 1.4, depth: 130)
print(exceedsMOD) // true
```

> Since: 0.9

### Returns

Boolean determining if depth exceeds maximum operating depth for specified `DKGas`.
