# Minecraft-app-
DOCTYPE html>
mhtml lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <title>Minecraft WebAR 遊戲</title>
  <script src="https://cdn.8thwall.com/web/aframe/8frame/8frame.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.149.0/build/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.149.0/examples/js/loaders/GLTFLoader.js"></script>
  <style>
    body { margin: 0; overflow: hidden; font-family: sans-serif; }
    #ui {
      position: absolute; top: 10px; left: 10px; z-index: 10; background: rgba(0,0,0,0.6);
      padding: 10px; border-radius: 8px; color: white;
    }
    button {
      margin: 4px; padding: 8px; font-size: 16px;
    }
  </style>
</head>
<body>
  <div id="ui">
    <p>選擇方塊：</p>
    <button onclick="selectBlock('stone')">石頭</button>
    <button onclick="selectBlock('dirt')">泥土</button>
    <button onclick="selectBlock('wood')">木頭</button>
  </div>

  <a-scene xrextras-gesture-detector xrextras-runtime>
    <a-camera position="0 1.6 0" look-controls></a-camera>

    <!-- 放置的方塊會加在這裡 -->
    <a-entity id="block-container"></a-entity>

    <a-entity xrextras-ground-detection id="ground" visible="false"></a-entity>
  </a-scene>

  <script>
    let selectedBlock = 'stone';
    const models = {
      stone: 'https://modelurl.com/stone.glb',
      dirt: 'https://modelurl.com/dirt.glb',
      wood: 'https://modelurl.com/wood.glb'
    };

    function selectBlock(type) {
      selectedBlock = type;
    }

    const scene = document.querySelector('a-scene');
    const container = document.getElementById('block-container');

    scene.addEventListener('click', (e) => {
      const touchPoint = e.detail.intersection.point;
      const block = document.createElement('a-entity');
      block.setAttribute('gltf-model', models[selectedBlock]);
      block.setAttribute('position', `${touchPoint.x} ${touchPoint.y} ${touchPoint.z}`);
      block.setAttribute('scale', '0.5 0.5 0.5');
      block.setAttribute('gesture-handler', '');
      block.setAttribute('removable', '');
      container.appendChild(block);
    });

    AFRAME.registerComponent('removable', {
      init: function () {
        let timeout;
        this.el.addEventListener('mousedown', () => {
          timeout = setTimeout(() => {
            this.el.parentNode.removeChild(this.el);
          }, 2000);
        });
        this.el.addEventListener('mouseup', () => {
          clearTimeout(timeout);
        });
      }
    });
  </script>
</body>
</html>
