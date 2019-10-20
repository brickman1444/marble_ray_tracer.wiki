I tried exploring using web workers to parallelize the rendering to get a better framerate.

After getting one web worker to do all the wasm calls to render and then sending the rendered output back to the main thread, the main thread still took about 50 milliseconds to create an ImageData with the new Uint8ClampedArray and put that into the canvas with putImageData(). Even if the wasm time was negligible I don't expect that canvas time to go down, especially if I added more web workers who had to combine their results later. That would cap the framerate at around 20 fps. 

I'm going to try WebGL to see if that speeds up the rendering time.

References:
* https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API
* https://github.com/VictorGavrish/rust-wasm-worker-template/blob/master/www/webpack.config.js
* https://asquera.de/blog/2018-10-01/webassembly-and-wasm-bindgen/