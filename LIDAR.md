This is how to use the LIDAR class file.

First off. Here is the [Javadoc](https://barlow-robotics.github.io/NinjaLib/docs/org/frc/team4572/LimeLight/LimeLight.html)

## Example
```Java
	LimeLight limelight;
	public limeLightExample() {
		limelight = new LimeLight();
	}
```



```Java	
	public void getLimelightData() {
		boolean hastarget = limelight.hasTarget;
		
		if(hastarget) {
			System.out.println("X-Offset: " + limelight.xOffset);
			System.out.println("Y-Offset: " + limelight.yOffset);
			System.out.println("Pipeline: " + limelight.pipeline);
		}
	}
```