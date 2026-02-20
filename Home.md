Welcome to the Kiski-FTC-20420-TeamCode wiki!
package org.firstinspires.ftc.teamcode.auton;

import com.acmerobotics.roadrunner.geometry.Pose2d;
import com.acmerobotics.roadrunner.trajectory.Trajectory;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.Servo;

import org.firstinspires.ftc.teamcode.drive.SampleMecanumDrive;

@Autonomous(name = "Auto Shoot RR", group = "Autonomous")
public class AutoShootRR extends LinearOpMode {

    private DcMotor shooter;
    private Servo indexer;
    private Servo angleServo;

    // Replace with your vision class
    private TargetVision vision;

    @Override
    public void runOpMode() throws InterruptedException {

        // ---------------------
        // Hardware Init
        // ---------------------
        SampleMecanumDrive drive = new SampleMecanumDrive(hardwareMap);

        shooter = hardwareMap.get(DcMotor.class, "shooter");
        indexer = hardwareMap.get(Servo.class, "indexer");
        angleServo = hardwareMap.get(Servo.class, "angleServo");

        vision = new TargetVision(hardwareMap);

        drive.setPoseEstimate(new Pose2d(0, 0, 0));

        telemetry.addLine("Initialized");
        telemetry.update();

        waitForStart();
        if (isStopRequested()) return;

        // ---------------------
        // Scan Target
        // ---------------------
        TargetVision.TargetPosition detectedTarget = vision.getTarget();

        telemetry.addData("Detected", detectedTarget);
        telemetry.update();

        // ---------------------
        // Drive to Shooting Position
        // ---------------------
        Trajectory shootPos = drive.trajectoryBuilder(drive.getPoseEstimate())
                .forward(36)
                .build();

        drive.followTrajectory(shootPos);

        // ---------------------
        // Adjust Shooter Based on Vision
        // ---------------------
        adjustShooter(detectedTarget);

        // ---------------------
        // Shoot Ball
        // ---------------------
        shootBall();

        sleep(1000);
    }

    private void adjustShooter(TargetVision.TargetPosition target) {

        switch (target) {
            case LEFT:
                angleServo.setPosition(0.3);
                shooter.setPower(0.75);
                break;

            case CENTER:
                angleServo.setPosition(0.5);
                shooter.setPower(0.85);
                break;

            case RIGHT:
                angleServo.setPosition(0.7);
                shooter.setPower(0.95);
                break;
        }

        sleep(1500); // spin up shooter
    }

    private void shootBall() {
        indexer.setPosition(1.0);
        sleep(500);
        indexer.setPosition(0.0);
        shooter.setPower(0);
    }
}

#SKELETON:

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



#Steps layouts:

Robot starts

Camera scans target

RoadRunner drives to shooting location

Shooter angle & power adjust based on target

Servo feeds ball

Shooter stops


#velocity control

shooter.setMode(DcMotor.RunMode.RUN_USING_ENCODER);

#D- shooting
double distance = vision.getDistance();
double requiredAngle = calculateAngle(distance);

sita= 1/2 sin^-1 (gd/v^2)