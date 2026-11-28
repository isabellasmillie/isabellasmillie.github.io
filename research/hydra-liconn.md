---
layout: default
title: "Hydra LICONN: Building the full connectome via expansion microscopy"
permalink: /research/hydra-liconn/
neuroglancer_url: 'https://neuroglancer-demo.appspot.com/#!%7B%22dimensions%22:%7B%22z%22:%5B2.998661909009813e-7%2C%22m%22%5D%2C%22y%22:%5B3.014842512598992e-7%2C%22m%22%5D%2C%22x%22:%5B3.0148177288224473e-7%2C%22m%22%5D%7D%2C%22position%22:%5B1448.933837890625%2C5051.203125%2C4424%5D%2C%22crossSectionScale%22:33.11545195869233%2C%22projectionScale%22:16384%2C%22layers%22:%5B%7B%22type%22:%22image%22%2C%22source%22:%7B%22url%22:%22s3://dragonfly-expansion-data/merged_3_12.ome.zarr/%7Czarr2:%22%2C%22transform%22:%7B%22outputDimensions%22:%7B%22t%27%22:%5B0.001%2C%22s%22%5D%2C%22c%27%22:%5B1%2C%22%22%5D%2C%22z%22:%5B2.998661909009813e-7%2C%22m%22%5D%2C%22y%22:%5B3.014842512598992e-7%2C%22m%22%5D%2C%22x%22:%5B3.0148177288224473e-7%2C%22m%22%5D%7D%7D%7D%2C%22localDimensions%22:%7B%22t%27%22:%5B0.001%2C%22s%22%5D%2C%22c%27%22:%5B1%2C%22%22%5D%7D%2C%22localPosition%22:%5B0%2C0%5D%2C%22tab%22:%22rendering%22%2C%22shaderControls%22:%7B%22normalized%22:%7B%22range%22:%5B308%2C0%5D%7D%7D%2C%22name%22:%22merged_3_12.ome.zarr%22%7D%5D%2C%22selectedLayer%22:%7B%22visible%22:true%2C%22layer%22:%22merged_3_12.ome.zarr%22%7D%2C%22layout%22:%224panel-alt%22%2C%22uiControlVisibility%22:%7B%7D%7D'
---

<p class="tab-label tab-label--research">Research</p>
<h1><em>Hydra</em> LICONN: Building the full connectome via expansion microscopy</h1>

<h2 class="liconn-heading">Light-microscopy-based connectomics: 16-fold expansion of <em>Hydra</em> whole-body samples</h2>
<p class="hydra-caption">I optimized <a href="https://www.nature.com/articles/s41586-025-08985-1">Tavakoli et al.</a>'s iterative expansion protocol for <em>Hydra</em>'s whole body. To achieve segmentable data, we use a pan-protein fluorescent label and neuron-specific antibodies.</p>
<div class="hydra-gallery liconn-image-grid liconn-image-grid--protocol">
  <figure><a href="{{ '/assets/images/LICONNProtocol.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/LICONNProtocol.jpeg' | relative_url }}" alt="Protocol for iterative expansion microscopy"></a></figure>
  <figure><a href="{{ '/assets/images/HydraTriExpanded.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/HydraTriExpanded.jpeg' | relative_url }}" alt="Expanded Hydra specimen"></a></figure>
</div>

<h2 class="liconn-heading">Confocal imaging of expanded <em>Hydra</em></h2>
<p class="hydra-caption">After ordering a new Andor Dragonfly spin-disc confocal imaging system, overseeing its installation, and receiving training on its acquisition software, I established an imaging protocol to accurately and efficiently capture an expanded, hydrogel-embedded <em>Hydra</em> volumetrically.</p>
<div class="hydra-gallery liconn-image-grid">
  <figure><a href="{{ '/assets/images/Dragonfly.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/Dragonfly-display.jpg' | relative_url }}" alt="Andor Dragonfly confocal microscope"></a></figure>
  <figure><a href="{{ '/assets/images/DragonflyImage.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/DragonflyImage-display.jpg' | relative_url }}" alt="Confocal image captured using the Dragonfly system"></a></figure>
</div>

<h2 class="liconn-heading">Alignment of imaged volumes</h2>
<p class="hydra-caption">Due to objective working-distance limits, a blockfacing technique had to be applied during volumetric imaging. I imaged as much gel as possible, then used a vibratome to remove a portion of the previously imaged gel, leaving a small amount to capture an overlap. This overlap is used to computationally align the separate volumes.</p>
<div class="hydra-gallery liconn-image-grid liconn-image-grid--alignment">
  <figure><a href="{{ '/assets/images/Aug_BF_3.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/Aug_BF_3.jpeg' | relative_url }}" alt="Blockfaced volume section"></a></figure>
  <figure><a href="{{ '/assets/images/AlignedBlocks.jpeg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/AlignedBlocks.jpeg' | relative_url }}" alt="Aligned volumetric image blocks"></a></figure>
</div>

<h2 class="liconn-heading">Complete <em>Hydra</em> foot volume</h2>
<p class="hydra-interactive-caption">Hover over a plane, hold shift, and scroll to explore <em>Hydra</em>'s foot. Hold Ctrl and scroll to zoom into individual cells.</p>
{% assign neuroglancer_minimized_url = page.neuroglancer_url | replace: '%22selectedLayer%22:%7B%22visible%22:true', '%22selectedLayer%22:%7B%22visible%22:false' %}
<iframe class="neuroglancer-viewer" src="{{ neuroglancer_minimized_url | escape }}"
  title="Interactive Neuroglancer view of the Hydra LICONN volume"
  allowfullscreen loading="lazy"></iframe>
<p class="neuroglancer-link"><a href="{{ neuroglancer_minimized_url | escape }}" target="_blank" rel="noopener">Open Neuroglancer in a new tab</a></p>

<h2 class="liconn-heading">Segmentation and 3D reconstruction</h2>
<p class="hydra-caption">Using webKnossos segmentation software, my team of undergraduates has begun annotating our volumetric data. For rapid and reliable data access, webKnossos livestreams our Zarr volume from our AWS bucket.</p>
<figure class="liconn-segmentation-video">
  <video autoplay muted loop playsinline preload="metadata" controls>

    <source src="{{ '/assets/videos/research/webknossos_animation_Donkey_PanP_singletile.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support this MP4 video.
  </video>
</figure>

<div class="liconn-neuron-grid">
  <section>
    <h3>Endodermal neuron</h3>
    <div class="liconn-model-slot liconn-neuron-viewer" id="endodermal-neuron-model">
      <div class="model-canvas-helper">Drag to rotate, scroll to zoom</div>
      <div class="model-canvas-loading">Loading model...</div>
    </div>
  </section>
  <section>
    <h3>Ectodermal neuron</h3>
    <div class="liconn-model-slot liconn-neuron-viewer" id="ectodermal-neuron-model">
      <div class="model-canvas-helper">Drag to rotate, scroll to zoom</div>
      <div class="model-canvas-loading">Loading model...</div>
    </div>
  </section>
</div>

<h3 class="liconn-model-heading">Ectodermal neuron connection</h3>
<div class="liconn-model-slot liconn-model-slot--wide liconn-connection-viewer" id="ectodermal-connection-viewer">
  <div class="model-canvas-helper">Drag to rotate, right-drag to pan, scroll to zoom</div>
  <div class="model-canvas-loading" id="ectodermal-connection-loading">Loading neurons...</div>
  <div class="liconn-model-controls" aria-label="Neuron visibility and transparency controls">
    <fieldset data-ect-cell="neuron-1">
      <legend>Neuron 1</legend>
      <label class="liconn-cell-visible"><input type="checkbox" data-cell-visible checked> Visible</label>
      <label class="liconn-cell-opacity">Transparency <input type="range" min="0" max="100" value="50" data-cell-opacity aria-label="Neuron 1 transparency"></label>
    </fieldset>
    <fieldset data-ect-cell="neuron-2">
      <legend>Neuron 2</legend>
      <label class="liconn-cell-visible"><input type="checkbox" data-cell-visible checked> Visible</label>
      <label class="liconn-cell-opacity">Transparency <input type="range" min="0" max="100" value="50" data-cell-opacity aria-label="Neuron 2 transparency"></label>
    </fieldset>
    <fieldset data-ect-cell="neuron-3">
      <legend>Neuron 3</legend>
      <label class="liconn-cell-visible"><input type="checkbox" data-cell-visible checked> Visible</label>
      <label class="liconn-cell-opacity">Transparency <input type="range" min="0" max="100" value="0" data-cell-opacity aria-label="Neuron 3 transparency"></label>
    </fieldset>
  </div>
</div>

<h3 class="liconn-model-heading">Neuromuscular connections</h3>

<p class="model-legend"><span class="model-legend__muscles">Muscles</span><span class="model-legend__neurons">Neurons</span><span class="model-legend__unknown">Unknown 'ring' structure</span></p>
<div class="model-canvas-wrapper" id="hydra-model-container">
  <div class="model-canvas-helper">Drag to rotate, scroll to zoom</div>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.161.0/build/three.module.js"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'https://cdn.jsdelivr.net/npm/three@0.161.0/examples/jsm/controls/OrbitControls.js';
import { GLTFLoader } from 'https://cdn.jsdelivr.net/npm/three@0.161.0/examples/jsm/loaders/GLTFLoader.js';
import { DRACOLoader } from 'https://cdn.jsdelivr.net/npm/three@0.161.0/examples/jsm/loaders/DRACOLoader.js';

const container = document.getElementById('hydra-model-container');
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(container.clientWidth, container.clientHeight);
container.appendChild(renderer.domElement);

const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.dampingFactor = 0.05;
controls.autoRotate = false;
controls.target.set(0, 0, 0);

const loadingOverlay = document.createElement('div');
loadingOverlay.className = 'model-canvas-loading';
loadingOverlay.textContent = 'Loading model…';
container.appendChild(loadingOverlay);

const ambient = new THREE.AmbientLight(0xffffff, 0.8);
scene.add(ambient);

const directional = new THREE.DirectionalLight(0xffffff, 0.7);
directional.position.set(5, 10, 7.5);
scene.add(directional);

const dracoLoader = new DRACOLoader();
dracoLoader.setDecoderPath('https://www.gstatic.com/draco/v1/decoders/');
dracoLoader.setDecoderConfig({ type: 'js' });
dracoLoader.preload();

const loader = new GLTFLoader();
loader.setDRACOLoader(dracoLoader);

const connectionContainer = document.getElementById('ectodermal-connection-viewer');
const connectionLoading = document.getElementById('ectodermal-connection-loading');
const connectionScene = new THREE.Scene();
const connectionCamera = new THREE.PerspectiveCamera(45, 1, 0.1, 1000);
const connectionRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
connectionRenderer.outputColorSpace = THREE.SRGBColorSpace;
connectionRenderer.setPixelRatio(window.devicePixelRatio);
connectionContainer.appendChild(connectionRenderer.domElement);

const connectionControls = new OrbitControls(connectionCamera, connectionRenderer.domElement);
connectionControls.enableDamping = true;
connectionControls.dampingFactor = 0.05;
connectionControls.target.set(0, 0, 0);

connectionScene.add(new THREE.AmbientLight(0xffffff, 0.85));
const connectionLight = new THREE.DirectionalLight(0xffffff, 0.8);
connectionLight.position.set(5, 8, 7);
connectionScene.add(connectionLight);

const connectionGroup = new THREE.Group();
connectionScene.add(connectionGroup);
const connectionCells = [
  { url: '{{ "/assets/models/Ect_001.glb" | relative_url }}?v=2', color: '#3e8bff', name: 'Neuron 1' },
  { url: '{{ "/assets/models/Ect_002.glb" | relative_url }}?v=2', color: '#ef8b32', name: 'Neuron 2' },
  { url: '{{ "/assets/models/Ect_004.glb" | relative_url }}?v=2', color: '#f2cf45', name: 'Neuron 3' }
];
let loadedConnectionCells = 0;

const resizeConnectionViewer = () => {
  const width = connectionContainer.clientWidth;
  const height = connectionContainer.clientHeight;
  if (!width || !height) return;
  connectionCamera.aspect = width / height;
  connectionCamera.updateProjectionMatrix();
  connectionRenderer.setSize(width, height);
};

new ResizeObserver(resizeConnectionViewer).observe(connectionContainer);
resizeConnectionViewer();

const frameConnectionGroup = () => {
  const bounds = new THREE.Box3().setFromObject(connectionGroup);
  const center = bounds.getCenter(new THREE.Vector3());
  const radius = bounds.getBoundingSphere(new THREE.Sphere()).radius;
  connectionGroup.position.sub(center);
  connectionGroup.updateMatrixWorld(true);

  const verticalFov = THREE.MathUtils.degToRad(connectionCamera.fov);
  const horizontalFov = 2 * Math.atan(Math.tan(verticalFov / 2) * connectionCamera.aspect);
  const fitFov = Math.min(verticalFov, horizontalFov);
  const distance = (radius / Math.sin(fitFov / 2)) * 1.03;
  connectionCamera.position.set(distance / Math.sqrt(3), distance / Math.sqrt(3), distance / Math.sqrt(3));
  connectionCamera.near = Math.max(0.001, radius / 1000);
  connectionCamera.far = radius * 20;
  connectionCamera.lookAt(0, 0, 0);
  connectionCamera.updateProjectionMatrix();
  connectionControls.target.set(0, 0, 0);
  connectionControls.minDistance = radius * 0.03;
  connectionControls.maxDistance = distance * 4;
  connectionControls.update();
  connectionLoading.style.display = 'none';
};

connectionCells.forEach((cell, index) => {
  const controlsPanel = connectionContainer.querySelector(`[data-ect-cell="neuron-${index + 1}"]`);
  const visibleControl = controlsPanel.querySelector('[data-cell-visible]');
  const opacityControl = controlsPanel.querySelector('[data-cell-opacity]');

  loader.load(
    cell.url,
    (gltf) => {
      const model = gltf.scene;
      model.traverse((child) => {
        if (!child.isMesh) return;
        const materials = Array.isArray(child.material) ? child.material : [child.material];
        const cellMaterials = materials.map((material) => {
          const coloredMaterial = new THREE.MeshPhysicalMaterial({
            color: cell.color,
            roughness: 0.12,
            metalness: 0.08,
            clearcoat: 1,
            clearcoatRoughness: 0.05,
            side: material.side,
            vertexColors: material.vertexColors,
            flatShading: material.flatShading
          });
          const initialOpacity = 1 - Number(opacityControl.value) / 100;
          coloredMaterial.opacity = initialOpacity;
          coloredMaterial.transparent = initialOpacity < 1;
          coloredMaterial.depthWrite = initialOpacity >= 1;
          coloredMaterial.needsUpdate = true;
          return coloredMaterial;
        });
        child.material = Array.isArray(child.material) ? cellMaterials : cellMaterials[0];
      });

      connectionGroup.add(model);
      visibleControl.addEventListener('change', () => {
        model.visible = visibleControl.checked;
      });
      opacityControl.addEventListener('input', () => {
        const opacity = 1 - Number(opacityControl.value) / 100;
        model.traverse((child) => {
          if (!child.isMesh) return;
          const materials = Array.isArray(child.material) ? child.material : [child.material];
          materials.forEach((material) => {
            material.opacity = opacity;
            material.transparent = opacity < 1;
            material.depthWrite = opacity >= 1;
            material.needsUpdate = true;
          });
        });
      });

      loadedConnectionCells += 1;
      if (loadedConnectionCells === connectionCells.length) frameConnectionGroup();
    },
    undefined,
    (error) => {
      const detail = error?.message || (error?.target?.status ? `HTTP ${error.target.status}` : 'check the browser console');
      connectionLoading.textContent = `Failed to load ${cell.name}: ${detail}`;
      console.error(`${cell.name} model load error:`, error);
    }
  );
});

const neuronContainer = document.getElementById('endodermal-neuron-model');
const neuronScene = new THREE.Scene();
const neuronCamera = new THREE.PerspectiveCamera(45, 1, 0.1, 1000);
neuronCamera.up.set(0, 0, 1);
const neuronRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
neuronRenderer.outputColorSpace = THREE.SRGBColorSpace;
neuronRenderer.setPixelRatio(window.devicePixelRatio);
neuronContainer.appendChild(neuronRenderer.domElement);

neuronScene.add(new THREE.AmbientLight(0xffffff, 0.8));
const neuronDirectionalLight = new THREE.DirectionalLight(0xffffff, 0.7);
neuronDirectionalLight.position.set(5, 10, 7.5);
neuronScene.add(neuronDirectionalLight);

const neuronControls = new OrbitControls(neuronCamera, neuronRenderer.domElement);
neuronControls.enableDamping = true;
neuronControls.dampingFactor = 0.05;
neuronControls.enablePan = false;
neuronControls.minPolarAngle = Math.PI / 2;
neuronControls.maxPolarAngle = Math.PI / 2;
neuronControls.target.set(0, 0, 0);

const ectodermalContainer = document.getElementById('ectodermal-neuron-model');
const ectodermalScene = new THREE.Scene();
const ectodermalCamera = new THREE.PerspectiveCamera(45, 1, 0.1, 1000);
const ectodermalRenderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
ectodermalRenderer.outputColorSpace = THREE.SRGBColorSpace;
ectodermalRenderer.setPixelRatio(window.devicePixelRatio);
ectodermalContainer.appendChild(ectodermalRenderer.domElement);

ectodermalScene.add(new THREE.AmbientLight(0xffffff, 0.8));
const ectodermalDirectionalLight = new THREE.DirectionalLight(0xffffff, 0.7);
ectodermalDirectionalLight.position.set(5, 10, 7.5);
ectodermalScene.add(ectodermalDirectionalLight);

const ectodermalControls = new OrbitControls(ectodermalCamera, ectodermalRenderer.domElement);
ectodermalControls.enableDamping = true;
ectodermalControls.dampingFactor = 0.05;
ectodermalControls.enablePan = false;
ectodermalControls.minPolarAngle = Math.PI / 2;
ectodermalControls.maxPolarAngle = Math.PI / 2;
ectodermalControls.target.set(0, 0, 0);

const resizeEctodermalViewer = () => {
  const width = ectodermalContainer.clientWidth;
  const height = ectodermalContainer.clientHeight;
  if (!width || !height) return;
  ectodermalCamera.aspect = width / height;
  ectodermalCamera.updateProjectionMatrix();
  ectodermalRenderer.setSize(width, height);
};

new ResizeObserver(resizeEctodermalViewer).observe(ectodermalContainer);
resizeEctodermalViewer();

loader.load(
  '{{ "/assets/models/Ect_001_full.glb" | relative_url }}?v=1',
  (gltf) => {
    const model = gltf.scene;
    const pivot = new THREE.Group();
    ectodermalScene.add(pivot);
    pivot.add(model);
    model.traverse((child) => {
      if (!child.isMesh) return;
      const materials = Array.isArray(child.material) ? child.material : [child.material];
      const redPurpleMaterials = materials.map((material) => new THREE.MeshPhysicalMaterial({
        color: '#a34778',
        roughness: 0.12,
        metalness: 0.08,
        clearcoat: 1,
        clearcoatRoughness: 0.05,
        side: material.side,
        vertexColors: material.vertexColors,
        flatShading: material.flatShading
      }));
      child.material = Array.isArray(child.material) ? redPurpleMaterials : redPurpleMaterials[0];
    });

    const bounds = new THREE.Box3().setFromObject(model);
    const center = bounds.getCenter(new THREE.Vector3());
    const radius = bounds.getBoundingSphere(new THREE.Sphere()).radius;
    pivot.position.set(-center.x, -center.y, -center.z);
    pivot.updateMatrixWorld(true);

    const verticalFov = THREE.MathUtils.degToRad(ectodermalCamera.fov);
    const horizontalFov = 2 * Math.atan(Math.tan(verticalFov / 2) * ectodermalCamera.aspect);
    const fitFov = Math.min(verticalFov, horizontalFov);
    const distance = (radius / Math.sin(fitFov / 2)) * 1.03;
    ectodermalCamera.position.set(distance / Math.sqrt(2), 0, distance / Math.sqrt(2));
    ectodermalCamera.near = Math.max(0.001, radius / 1000);
    ectodermalCamera.far = radius * 20;
    ectodermalCamera.lookAt(0, 0, 0);
    ectodermalCamera.updateProjectionMatrix();
    ectodermalControls.minDistance = radius * 0.05;
    ectodermalControls.maxDistance = distance * 4;
    ectodermalControls.update();
    ectodermalContainer.querySelector('.model-canvas-loading').style.display = 'none';
  },
  undefined,
  (error) => {
    const loading = ectodermalContainer.querySelector('.model-canvas-loading');
    loading.textContent = `Failed to load Ectodermal neuron: ${error?.message || 'check the browser console'}`;
    console.error('Ectodermal neuron model load error:', error);
  }
);

const resizeNeuronViewer = () => {
  const width = neuronContainer.clientWidth;
  const height = neuronContainer.clientHeight;
  if (!width || !height) return;
  neuronCamera.aspect = width / height;
  neuronCamera.updateProjectionMatrix();
  neuronRenderer.setSize(width, height);
};

new ResizeObserver(resizeNeuronViewer).observe(neuronContainer);
resizeNeuronViewer();

loader.load(
  '{{ "/assets/models/mesh-8.glb" | relative_url }}',
  (gltf) => {
    const neuronModel = gltf.scene;
    const neuronPivot = new THREE.Group();
    neuronScene.add(neuronPivot);
    neuronPivot.add(neuronModel);
    neuronModel.traverse((child) => {
      if (!child.isMesh) return;
      const materials = Array.isArray(child.material) ? child.material : [child.material];
      const glossyMaterials = materials.map((material) => new THREE.MeshPhysicalMaterial({
        color: '#66d9ff',
        roughness: 0.12,
        metalness: 0.08,
        clearcoat: 1,
        clearcoatRoughness: 0.05,
        side: material.side,
        vertexColors: material.vertexColors,
        flatShading: material.flatShading
      }));
      child.material = Array.isArray(child.material) ? glossyMaterials : glossyMaterials[0];
    });

    const neuronBounds = new THREE.Box3().setFromObject(neuronModel);
    const neuronCenter = neuronBounds.getCenter(new THREE.Vector3());
    const neuronRadius = neuronBounds.getBoundingSphere(new THREE.Sphere()).radius;
    neuronPivot.position.set(-neuronCenter.x, -neuronCenter.y, -neuronCenter.z);
    neuronPivot.updateMatrixWorld(true);

    const verticalFov = THREE.MathUtils.degToRad(neuronCamera.fov);
    const horizontalFov = 2 * Math.atan(Math.tan(verticalFov / 2) * neuronCamera.aspect);
    const fitFov = Math.min(verticalFov, horizontalFov);
    const neuronDistance = (neuronRadius / Math.sin(fitFov / 2)) * 1.03;
    neuronCamera.position.set(neuronDistance / 1.4, neuronDistance / 1.4, 0);
    neuronCamera.near = Math.max(0.001, neuronRadius / 1000);
    neuronCamera.far = neuronRadius * 20;
    neuronCamera.lookAt(0, 0, 0);
    neuronCamera.updateProjectionMatrix();
    neuronControls.maxDistance = neuronDistance * 4;
    neuronControls.minDistance = neuronRadius * 0.05;
    neuronControls.update();
    neuronContainer.querySelector('.model-canvas-loading').style.display = 'none';
  },
  undefined,
  (error) => {
    neuronContainer.querySelector('.model-canvas-loading').textContent = 'Failed to load model';
    console.error('Endodermal neuron model load error:', error);
  }
);

loader.load(
  '{{ "/assets/models/CoronalHydra3Dmodel-optimized.glb" | relative_url }}',
  (gltf) => {
    const model = gltf.scene;
    scene.add(model);

    model.traverse((child) => {
      if (child.isMesh) {
        child.castShadow = true;
        child.receiveShadow = true;
        if (child.material) {
          if (child.material.map) {
            child.material.map.encoding = THREE.sRGBEncoding;
          }
          child.material.needsUpdate = true;
        }
      }
    });

    const box = new THREE.Box3().setFromObject(model);
    const size = box.getSize(new THREE.Vector3());
    const center = box.getCenter(new THREE.Vector3());
    model.position.sub(center);

    const maxDim = Math.max(size.x, size.y, size.z, 1);
    const zoomDistance = maxDim * 0.15; // very deep 900% zoom
    camera.position.set(-zoomDistance * 1.1, zoomDistance * 1.35, zoomDistance * 0.2);
    camera.near = Math.max(0.001, maxDim / 200);
    camera.far = maxDim * 20;
    camera.updateProjectionMatrix();
    camera.lookAt(0, 0, 0);

    controls.maxDistance = maxDim * 6;
    controls.minDistance = maxDim * 0.25;
    controls.target.set(0, 0, 0);
    controls.update();

    loadingOverlay.style.display = 'none';
  },
  (xhr) => {
    if (xhr.lengthComputable) {
      const percent = Math.round((xhr.loaded / xhr.total) * 100);
      loadingOverlay.textContent = `Loading model ${percent}%`;
    }
  },
  (error) => {
    loadingOverlay.textContent = 'Failed to load model';
    loadingOverlay.style.opacity = '1';
    console.error('Model load error:', error);
  }
);

function resize() {
  const width = container.clientWidth;
  const height = container.clientHeight;
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  renderer.setSize(width, height);
}

window.addEventListener('resize', resize);
resize();

function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
  connectionControls.update();
  connectionRenderer.render(connectionScene, connectionCamera);
  neuronControls.update();
  neuronRenderer.render(neuronScene, neuronCamera);
  ectodermalControls.update();
  ectodermalRenderer.render(ectodermalScene, ectodermalCamera);
}
animate();
</script>
