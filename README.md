<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Gesture-Based 3D Particle System</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body { margin: 0; overflow: hidden; background: black; }
    #hud {
      position: fixed;
      top: 10px;
      left: 10px;
      color: white;
      font-family: monospace;
      z-index: 10;
    }
    select {
      margin-top: 5px;
      background: black;
      color: white;
    }
  </style>
</head>
<body>

<div id="hud">
  Hand Openness: <span id="openVal">0</span><br />
  Pattern:
  <select id="pattern">
    <option>Sphere</option>
    <option>Cube</option>
    <option>Ring</option>
    <option>Spiral</option>
    <option>Random</option>
  </select>
</div>

<video id="video" autoplay playsinline style="display:none"></video>

<script type="module">
import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";
import { Hands } from "https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js";
import { Camera } from "https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js";

/* THREE SCENE */
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, innerWidth / innerHeight, 0.1, 100);
camera.position.z = 4;

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

/* PARTICLES */
const COUNT = 2000;
const geometry = new THREE.BufferGeometry();
const positions = new Float32Array(COUNT * 3);

function generatePattern(type) {
  for (let i = 0; i < COUNT; i++) {
    let x=0,y=0,z=0;

    if (type === "Sphere") {
      const a = Math.random()*Math.PI*2;
      const b = Math.random()*Math.PI;
      x = Math.sin(b)*Math.cos(a);
      y = Math.sin(b)*Math.sin(a);
      z = Math.cos(b);
    } else if (type === "Ring") {
      const a = Math.random()*Math.PI*2;
      x = Math.cos(a); z = Math.sin(a);
    } else if (type === "Spiral") {
      const t = i/COUNT*Math.PI*10;
      x = Math.cos(t);
      y = i/COUNT - 0.5;
      z = Math.sin(t);
    } else {
      x = Math.random()-0.5;
      y = Math.random()-0.5;
      z = Math.random()-0.5;
    }

    positions.set([x,y,z], i*3);
  }
  geometry.setAttribute("position", new THREE.BufferAttribute(positions,3));
}
generatePattern("Sphere");

/* SHADER */
const material = new THREE.ShaderMaterial({
  uniforms: { uOpen:{value:0} },
  vertexShader: `
    uniform float uOpen;
    void main(){
      vec3 p = position * mix(1.0,3.0,uOpen);
      gl_Position = projectionMatrix * modelViewMatrix * vec4(p,1.0);
      gl_PointSize = 2.5;
    }
  `,
  fragmentShader: `
    void main(){ gl_FragColor = vec4(0.0,1.0,1.0,1.0); }
  `
});

const points = new THREE.Points(geometry, material);
scene.add(points);

/* HAND TRACKING */
const video = document.getElementById("video");
let openness = 0;

const hands = new Hands({
  locateFile: f => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${f}`
});

hands.setOptions({
  maxNumHands: 1,
  minDetectionConfidence: 0.7,
  minTrackingConfidence: 0.7
});

hands.onResults(r => {
  if (!r.multiHandLandmarks) return;
  const lm = r.multiHandLandmarks[0];
  const d = Math.hypot(lm[12].x-lm[0].x, lm[12].y-lm[0].y);
  openness = Math.min(Math.max((d-0.1)*3,0),1);
  openVal.textContent = openness.toFixed(2);
});

new Camera(video,{
  onFrame: async()=>hands.send({image:video}),
  width:640,height:480
}).start();

/* UI */
pattern.onchange = e => generatePattern(e.target.value);

/* LOOP */
function animate(){
  material.uniforms.uOpen.value = openness;
  renderer.render(scene,camera);
  requestAnimationFrame(animate);
}
animate();

window.onresize = ()=>{
  camera.aspect = innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
};
</script>

</body>
</html>