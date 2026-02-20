public class TargetVision {

    public enum TargetPosition {
        LEFT,
        CENTER,
        RIGHT
    }

    public TargetVision(HardwareMap hardwareMap) {
        // Initialize camera and pipeline
    }

    public TargetPosition getTarget() {

        // Replace with real detection logic
        return TargetPosition.CENTER;
    }
}


INTRO
Robot starts

Camera scans target

RoadRunner drives to shooting location

Shooter angle & power adjust based on target

Servo feeds ball

Shooter stops
