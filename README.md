# SpaceFlight

Ramps the DC motor for ride rotation and uses a servo to move the arm through the ride sequence.

[SpaceFlight on mini-fair](https://mini-fair.com/en/model/spaceflight/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_spaceflight-1.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_SpaceFlight-1.pdf)

## Build and upload

1. Copy [`spaceflight.ino`](spaceflight.ino) into a folder named `spaceflight` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Install **Servo** from Library Manager. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D10 | Motor driver enable (PWM) |
| D5, D6 | Motor driver direction inputs |
| D9 | Lift servo |

## Configuration

Set `minpos` and `maxpos` for the arm positions and `speed` for the motor PWM. Test the servo motion apart from the linkage first.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform and libraries. Downloadable model files follow the terms on their own listing.
