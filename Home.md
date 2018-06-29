# Music Store



## ⚠

The only browser supported is Chrome. If you can't see the scene because Chrome specifically blocks local file access for security reasons. Please click the link https://stackoverflow.com/questions/39007243/cannot-open-local-file-chrome-not-allowed-to-load-local-resource



## Introduction

We dsigned a virtual music store. 

You can browse in store, talk with the counter person, click to buy the products.



## Interaction

Mouse, Keyboard, Voice



## Functionality

- Move mouse to change direction
- "W, A, S, D", arrow key or click left mouse button(just forwarding) to move. 
- Move you mouse to a product you can see the label of its own.
- Click the counter person and speak something, you can get some interesting responses.
- Click an product you will open a "TaoBao" page where you can buy something real.



## Project Structure



###"Library"

All assets are in the "library" directory. Including models, music, images, scene.



###"Source"

You can see all the code in this directory.



**build**

The "build" directory contain the framework code.(Three.js, Artyom.js)

**controls**

The "controls" directory has the MyControls class. This is written by 杨晗 to implement controlling camera'movement and rotation. (Moving user's position and changing user's direction. )

**libs**

There are some toolkit we get from internet to assist development.

**loads**

They are some loaders are provide by Three.js framework.

**main.js**

It will init the scene.It also detemine what function will be called per frame and how handle different events.

**Item.js**

This is a class is responsible for providing uniform interfaces to implement all interaction of products.

**Paint.js**

It is like item class but it is for paints.

**speech.js**

Init artyom when we open the page.

**character&animation.js**

Loading the character and animation from .fbx file. It also detemine how to change current animation.

**addObjects.js**

Add trigger to every product.

**interactive.js**

Preset voice interaction



## implementation

Framework:Three.js+Artyom.js+unity3D



### 1.Scene (unity+Three.js)

We use unity editor to make scene and export as json file. Then import to browser by objectLoader.

    scene = new THREE.Scene();
    // Load scene - Begin
    var loader = new THREE.ObjectLoader();
    
    var url = './library/scene/musicShop.json';
    loader.load(url, function(obj) {
        setupScene(obj);
    });
    
    //**main.js function init()**



### 2.Camera & Controller (Three.js)

We init camera from scene file, and associate it with MyControls.

    function setupScene(result) {
        background = result;
        // find main camera by tag
        camera = findByUserData(background, "tag", "MainCamera");
        //calculate aspect. use window size.
        var winsize = renderer.getSize();
        camera.aspect = winsize.width / winsize.height;
        camera.updateProjectionMatrix();
    
        controls = new THREE.MyControls( camera );
        controls.movementSpeed = 10;
        controls.lookSpeed = 0.1;
        scene.add(background)
    }
    //**main.js**

 According to user input MyControls will update camera position and rotation per frame.

I will not talk about MyControls, because it is very long and complex. I make references to Three.js official examples and add some limits.



### 3.Raycaster (Three.js)

According to your camera and mouse position, we can get an object array your mouse point to by ray caster. We consider the first object as which you really want to point to.

    raycaster = new THREE.Raycaster();
    mouse = new THREE.Vector2();
    document.addEventListener( 'mousemove', onDocumentMouseMove, false );
    
    document.addEventListener( 'touchstart', onDocumentTouchStart, false );
    
    document.addEventListener( 'mousedown', onDocumentMouseDown, false );
    //**main.js function init()**

Initing the raycaster first, then register events to listen you mouse move and mouse click.

    function onDocumentMouseMove( event ) {
        event.preventDefault();
        mouse.x = ( event.clientX / window.innerWidth ) * 2 - 1;
        mouse.y = - ( event.clientY / window.innerHeight ) * 2 + 1;
    }
    
    function onDocumentTouchStart( event ) {
        event.preventDefault();
        event.clientX = event.touches[ 0 ].clientX;
        event.clientY = event.touches[ 0 ].clientY;
        onDocumentMouseDown( event );
    }
    
    function onDocumentMouseDown( event ) {
        event.preventDefault();
        mouse.x = ( event.clientX / renderer.domElement.clientWidth ) * 2 - 1;
        mouse.y = -( event.clientY / renderer.domElement.clientHeight ) * 2 + 1;
        
        raycaster.setFromCamera(mouse, camera);
        var intersects = raycaster.intersectObjects(objects);
        if (intersects.length <= 0) {
        } else {
            intersectObjects(intersects[ 0 ].object);
        }
    }
    
    function MouseTarget() {
        raycaster.setFromCamera( mouse, camera );
        var intersects = raycaster.intersectObjects(objects);
    
        if (intersects.length >0)
        {
            if(currentItem===undefined||lastTarget!==intersects[ 0 ].object)
            {//鼠标所指向的物品变更
                if(currentItem!==undefined)
                {
                    if(currentItem!==counterPerson)
                        currentItem.setLabelVisible(false);
                }
                console.log(intersects[ 0 ].object);
                //do response
                MouseTarget(intersects[ 0 ].object);
                
                if(currentItem!==undefined)
                {//处理前一个指向的物体
                    if(currentItem!==counterPerson)
                        currentItem.setLabelVisible(true);
                }
                lastTarget=intersects[ 0 ].object;
            }
        }
    }
    //**main.js**

According to your target, we will do different response.



### 4.Label & Music

I will not talk about how to implement Item class initialization function too much. Just showing how to use the function.

    //                           ⬇前三个是触发器大小，中间三个是位置，后三个是旋转（旋转请配合PI食用）
    electricalPiano=new Item(3,1,1,-6.7,1,-27.5,0,0,0);
    //                       ⬇前三个是与盒子的相对位置，最后是label的文字图片，要只有文字背景透明的png格式图片！请参考HCI_Project/images文件夹内的图片
    electricalPiano.setLabel(0,1.2,0,"./library/images/pianoLabel.png");
    //                        ⬇触发音效，请找一个好听的！如果出现label没有声音请看报错提示，可能是浏览器设置问题
    electricalPiano.setAudio("./library/music/piano.mp3");
    
    //**addObjects.js  function addObjects_YH()**

You just need to set correct resources path and name. If the ray detecting the object, set it as the currentItem.

    if ( object === electricalPiano.box ) {
        // currentItem是个全局引用
        currentItem=electricalPiano;
    }
    //**addObjects.js function  MouseTarget_YH(object)**

Then the currentItem will be handle by function MouseTarget() (in main.js)



### 5.Character & Animation(Three.js)

    function actionInit() {
        var manager = new THREE.LoadingManager();
    
        var loader = new THREE.FBXLoader(manager);
        loader.load("./library/model/Happy.fbx", function (mesh) {
            counterPerson=mesh;
            mesh.scale.set(0.017,0.017,0.017);
            mesh.position.set(-15,0,-19);
            mesh.rotation.y=Math.PI;
            mesh.mixer = new THREE.AnimationMixer( mesh );
            mixers.push(mesh.mixer);
    
    
            ActHappy = mesh.mixer.clipAction(mesh.animations[ 0 ] );
    
            //action.play();
            scene.add(mesh);
            loader.load("./library/model/Thankful.fbx", function (mesh) {
                ActThank =counterPerson.mixer.clipAction(mesh.animations[ 0 ] );
    
    
            },undefined, function ( e ) {
                console.error( e );
    
            } );
    //**character&animation.js**

Load the 3d model and animation first.

Then we need to update animation per frame.

    function actionUpdate(current) {
    
        if (countDown===0)
        {
            ActHappy.play();
            if (currentAct!==undefined&&currentAct!==ActHappy)
                currentAct.stop();
            if(ActHappy!==undefined)
    
                free = true;
            countDown=300;
            currentAct=ActHappy
    
        }
    
        if ( mixers.length > 0 ) {
    
            for (var i = 0; i < mixers.length; i++) {
    
                mixers[i].update(current);
            }
        }
        countDown--;
    }
    //**character&animation.js**

I add a countDown to avoid  an animation is interrupted by another animation(Sudden switching can be strange). And i also set some animation, such as ActHappy, can be interrupted which will show when counter person is free(has no task). 

    function welcome()
    {
        DO(ActBow,82)
    }
    
    function DO(Act,time) {
        if(free===false) return;
        if (Act!==undefined)
            Act.play();
        if (currentAct!==undefined)
            currentAct.stop();
    
        countDown=time;
        free=false;
        currentAct=Act;
    }
    //**character&animation.js**

We need do different action in different situations.  Above, an action implementation example.



### 6.Voice  Interaction(Artyom.js)

The most important reason this web page just supported by Chrome because we use webkitSpeechRecognition. It is only available on the chromium browser.

The another way to implement speech recognition in our project is to development an back-end application, sending the voice file to cloud for recognition. But it's too much work. As we have to deploy the server to make everyone can experiment our project.

    artyom.initialize({
        lang:"en-GB",
        continuous:false,
        debug:true, // Show what recognizes in the Console
        listen:true, // Start listening after this
        speed:0.9, // Talk a little bit slow
        mode:"normal" // This parameter is not required as it will be normal by default
    });
    //**speech.js function waiting()**

    artyom.addCommands([
        {
            indexes: ["我想买钢琴", "piano", "钢琴", "我想买电钢琴", "electric piano", "电钢琴"],
            action: function (i) {
                artyom.say("it's right there! ");
                artyom.say("our electric piano is in good tune! ");
                find();//Action
                electricalPiano.find();
            }
        },
        {
            indexes: ["bass","贝斯","base"],
            action: function(i){
                artyom.say("it's right there!");
                find();
                bass1.find();
            }
        }]);
    //**interactive.js Speech_YH()**

It's very easy to use. So I don't need to explain too much again...



## Implemented requirements

It effectively implements the interaction between the online and offline scenarios of shopping, or the linkage between online and physical stores. Without going out of the house, users can truly experience the feeling of shopping in the supermarket, and also can quickly compare with the same products online. Not only save money, time and energy, but also enjoy the pleasure of strolling around the supermarket. In addition, if users really want to visit the physical stores, it is more convenient and efficient to simulate online stores in advance.



## Advantages of Our Program

- Lightweight
- Don't need to waste time to install any application(If you have Chrome)
- Encapsulating item and paint.



## Disadvantages of Our Program

- The Item class's constructor is a little ugly.

    constructor(sizeX,sizeY,sizeZ,positionX,positionY,positionZ,rotationX,rotationY,rotationZ)

- speech.js and interactive.js are confusing?(Why I separate them?)
- Cooperation way is naive...(We write code in different file and different function with name as suffix. Then copy to together.)



## Possible Improvement

- Better organization of code
- The better way to init Item class is implementing "setSize()", "setPosition()", "setRotation()" separately.
- Use git properly.
- Better with VR. (Three.js support)

