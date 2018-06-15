[Official docs](https://framer.com/getstarted/guides/prototype#scroll)

### Interrupting scroll
Use `layerName.onTapEnd ->` instead of `layerName.onTap ->`. For some reason the former allows the scroll to be interupted. The latter forces you to tap twice: first to interrupt the scroll, second to trigger the event.
