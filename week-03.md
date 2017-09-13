`public void onRandomDot(View view) { //create dot  
        Random random = new Random();  
        int centerX = random.nextInt(this.dotView.getWidth()); //ความกว้างของdotView  
        int centerY = random.nextInt(this.dotView.getHeight());  
  
        new Dot(centerX, centerY, 30, this);    
}  
  
protected void onDraw(Canvas canvas) { //draw dot  
        super.onDraw(canvas);  
        if (dots != null ) {  
            for (Dot dot : dots) {  
                paint.setColor(dot.getColor());  
                canvas.drawCircle(dot.getCenterX(), dot.getCenterY(), dot.getRadius(), paint);  
            }  
         

     

ArrayList<...> -name- = new ArrayList(); //create arrayli  
  
dotView.clearDot(); //clear arrayli  
  
Color.rgb(r, g, b) //code col  
  
public boolean onTouchEvent(MotionEvent event) { //ได้ตำแหน่งจุดที่แตะลงบนหน้าจอมาวาดจ  
        this.listener.onTouch(this, event  
  
        return super.onTouchEvent(event  
    }`