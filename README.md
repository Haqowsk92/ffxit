# ffxit
holograma
// Creat a new scene
const scene = new THREE.Scene();

// Creat a new camera
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);

// Creat a new renderer
const renderer = new THREE.WebGLRenderer({
  canvas: document.getElementById('canvas'),
  antialias: true
});

// Set the renderer size
renderer.setSize(window.innerWidth, window.innerHeight);

// Add the camera to the scene
scene.add(camera);

// Function to create a hologram of an enemy
function createHologram(enemy) {
  const geometry = new THREE.BoxGeometry(1, 2, 1);
  const material = new THREE.MeshBasicMaterial({ color: 0xff0000 });
  const hologram = new THREE.Mesh(geometry, material);

  // Set the hologram position
  hologram.position.x = enemy.position.x;
  hologram.position.y = enemy.position.y;
  hologram.position.z = enemy.position.z;

  // Add the hologram to the scene
  scene.add(hologram);
}

// Function to update the holograms
function updateHolograms() {
  // Get the enemies
  const enemies = getEnemies();

  // Create or update the holograms
  enemies.forEach((enemy) => {
    const hologram = scene.getObjectByName(`hologram-${enemy.id}`);

    if (!hologram) {
      createHologram(enemy);
    } else {
      hologram.position.x = enemy.position.x;
      hologram.position.y = enemy.position.y;
      hologram.position.z = enemy.position.z;
    }
  });
}

// Function to get the enemies
function getEnemies() {
  // Replace this with your own function to get the enemies
  return [
    { id: 1, position: { x: 10, y: 2, z: 5 } },
    { id: 2, position: { x: 20, y: 3, z: 10 } },
    { id: 3, position: { x: 30, y: 1, z: 15 } },
  ];
}

// Animate the scene
function animate() {
  requestAnimationFrame(animate);
  updateHolograms();
  renderer.render(scene, camera);
}

animate();
