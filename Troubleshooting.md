# Troubleshooting and diagnostics

[Italiano](Problemi-e-diagnostica) · [Wiki home](Home)

## Camera missing or low FPS

Check that Windows recognizes the camera and that another app is not using it. Search again, try an available format and compare requested and measured FPS. Advertised camera specifications may not match the actual rate in your setup.

## Car not identified or lap missing

Check car registration, camera position, ROI and finish line. Avoid hands, overlaps and reflections, and test each car separately at different speeds. Open the detections view to inspect tracks, identities and crossings.

Lowering the facilitated-identification threshold may attribute more crossings, but can also increase incorrect assignments. Test it with your own cars.

## JSONL diagnostics

In settings, enable diagnostics for the next camera openings. Open or reopen the camera, reproduce the issue and consult the JSONL status for the file location. Diagnostics contain technical data and may include driver names; they do not contain video. Review them before sharing.

For help, [open an issue](https://github.com/rovi92/Race-Turbo-Racing-Releases/issues) with app version, Windows version, camera, actual format/FPS, reproduction steps and what happened.
