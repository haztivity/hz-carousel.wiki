# Events and methods
## Events
The events are assigned through jquery in the common way:
### page.ts
```typescript
page.on(
    PageController.ON_RENDERED, null, (eventObject, $page: JQuery, pageController: PageController) => {
        //Find in the page the element that has slick
        $page.find('#myCarousel').on('beforeChange', (event, slick, currentSlide, nextSlide)=>{
            alert(`Slide changing, current: ${currentSlide}, next: ${nextSlide}`);
            console.log(`Slide changing, current: ${currentSlide}, next: ${nextSlide}`);
        });
    }
);
```
## Methods
The same with the methods:
### page.ts
```typescript
page.on(
    PageController.ON_RENDERED, null, (eventObject, $page: JQuery, pageController: PageController) => {
        //Find in the page the element that has slick
        let $myCarousel2 = $page.find('#myCarousel2');
        $page.find('#myCarousel2Next').on('click', (event, slick, currentSlide, nextSlide)=>{
            //Infoke method
            $myCarousel2.slick("slickNext");
        });
    }
);
```