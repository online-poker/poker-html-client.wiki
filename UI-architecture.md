The whole application is one single view with some overlays

There three UI concepts present in the application:
- Page block
- Page
- Popup

Page block is container for the pages. He manages views on different devices in consistent manner. On iPad there primary view and secondary view. Primary view is always displaying on the page, and secondary view is provide additional information and mainly react on the user input. On the phones just single page displayed, either primary or secondary.

Page is UI component which display some content which actionable by the user.

Popup is UI element which overlays the pages/page blocks and displayed when user action is required.