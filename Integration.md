noVNC is designed to be easily integrated into existing web sites with
the existing structure and styling.

At a minimum you must include the `vnc.js` and `ui.js` scripts and then call
UI.load(). For example:

    <head>
        <script src='include/vnc.js'></script>
        <script src="include/ui.js"></script>
    </head>
    <body>
        <div id='vnc'>Loading</div>

        <script>
            window.onload = function () {
                UI.load('vnc');
            }
        </script>
    </body>

See `vnc.html` and `vnc_auto.html` for examples. The file
`include/plain.css` has a list of stylable elements.

The `vnc.js` also includes other scripts within the `include`
sub-directory. The `VNC_uri_prefix` variable can be use override the
URL path to the `include` sub-directory.

