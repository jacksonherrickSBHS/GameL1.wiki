 var playerXpos = 
        var playerYpos = 
        var playerXspeed = 
        var playerYspeed = 
        var playerSize = 
        
        var brickXpos = 
        var brickYpos = 
        var brickYspeed = 
        var brickSize = 


        var brickCount = 

        var score = 
        var death = 

        var bricks = [];

        const LEFT_KEY = 
        const RIGHT_KEY = 
       
        var leftKeyPressed = false;
        var rightKeyPressed = false;
        
        var startingPos = true;

        var player = new Image();
 var brickSize = Math.floor(Math.random() * (50 - 20) + 20);
            var brickXpos = Math.floor(Math.random() * (canvas.width - brickSize));
            var brickYpos = Math.floor(Math.random() * (canvas.height - brickSize));
            var brickXSpeed = Math.floor(Math.random() * (15 - 2) + 2);
            var brickYSpeed = Math.floor(Math.random() * (15 - 2) + 2);

            var newBrickObject = {
                brickSize: brickSize,
                brickXpos: brickXpos,
                brickYpos: brickYpos,
                brickXSpeed: brickXSpeed,
                brickYSpeed: brickYSpeed
  function mainloop() {
function startPos() {
 function keyPressed(evt) {
  function keyReleased(evt) {
function playerMove() {
function bricksDraw() {
 function bricksMove() {
function randBrick() {
function drawImg(img, x, y, w, h) {
 function colorRect(x, y, w, h, c) {
 function colorText(msg,x,y,f,c){
 const LEFT_KEY = 37;
        const RIGHT_KEY = 39;
if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = true;
            }
            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = true;
            }
  if (evt.keyCode == LEFT_KEY) {
                leftKeyPressed = false;
            }
            if (evt.keyCode == RIGHT_KEY) {
                rightKeyPressed = false;
            }
if (rightKeyPressed && playerXpos < canvas.width - playerSize) {
                playerXpos += playerXspeed;

            }
            if (leftKeyPressed && playerXpos > 0) {
                playerXpos -= playerXspeed;
if (brick.brickXpos > canvas.width - brick.brickSize) {

                }//bricks move
                if (brick.brickYpos > canvas.height) {
                    brick.brickSize = Math.floor(Math.random() * (50 - 20) + 20);
                    brick.brickYpos = 0 - brick.brickSize;

                    brick.brickYSpeed = Math.floor(Math.random() * (15 - 3) + 3);
                    score++;

                } // collision
                if (brick.brickYpos + brick.brickSize > playerYpos && brickYpos < playerYpos + playerSize && brick.brickXpos + brick.brickSize > playerXpos && brick.brickXpos < playerXpos + playerSize){
                    console.log('hit');
                    startPos();
