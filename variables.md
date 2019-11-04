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