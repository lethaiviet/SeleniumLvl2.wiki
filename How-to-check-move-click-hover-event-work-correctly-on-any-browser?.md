Usually, We will test our website on cross-browsers to make sure that it could work correctly on all browsers. Unfortunately, some TCs regard to click/ move mouse/ hover does not work on a few browsers (ex: Safari, IE). To work around this problem, we can use the API of selenium to run Javascript directly.

Before writing Javascript code into a function, we could check it directly on the browser.
Open tool web dev, click "Console" tab

```Javascript
var simulateMouseEvent = function(element, eventName, coordX, coordY) {
  element.dispatchEvent(new MouseEvent(eventName, {
    view: window,
    bubbles: true,
    cancelable: true,
    clientX: coordX,
    clientY: coordY,
    button: 0
  }));
};


document.getElementByXPath = function(sValue) {
	var a = this.evaluate(sValue,this, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null);
	if (a.snapshotLength > 0) { return a.snapshotItem(0); } 
}; 


var elem = document.getElementByXPath("//*[name()='g' and contains(@class,'vertical')]/*[name()='line'][7]");



var box = elem.getBoundingClientRect(),
        coordX = box.left + (box.right - box.left) / 2,
        coordY = box.top + (box.bottom - box.top) / 2;
		
var elem2 = document.elementFromPoint(coordX, coordY);

simulateMouseEvent (elem, "mouseover", coordX, coordY);
simulateMouseEvent (elem, "mousedown", coordX, coordY);
simulateMouseEvent (elem, "mouseup", coordX, coordY);
simulateMouseEvent (elem, "click", coordX, coordY);
```

```Javascript
document.getElementByXPath = function(sValue) {
	var a = this.evaluate(sValue,this, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null);
	if (a.snapshotLength > 0) { return a.snapshotItem(0); } 
}; 

var arrayId = [109338,109790,110887,111194,111881,112463,111651,112427,112428,112429,108750,109792,111094,111597,111610,112485];

for (const id of arrayId) {
  console.log(id)
  
  var elem = document.getElementByXPath(`//input[@value='${id}']`);
  if(elem !== undefined) {
    elem.click()
  }
}
```