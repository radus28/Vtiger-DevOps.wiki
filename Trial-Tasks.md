# Trial Tasks
You may try below tasks before starting coding with CRM app

## Custom UIType
   1. Design a custom UIType which accepts a  YouTube Video URL when editing record in **Editview** 

       Editview

         ![http://cdn.radus28.com/media/uitype1.png](http://cdn.radus28.com/media/uitype1.png) 

       Example URL       

          `https://www.youtube.com/embed/VIDEO_ID`

   2. After saving, In Detail view, it should be possible to play the video in YouTube **embedded** player.

         ![http://cdn.radus28.com/media/youtube.png](http://cdn.radus28.com/media/youtube.png)

       You may use Iframes to embede. Example

      `<iframe id="ytplayer" type="text/html" width="640" height="360"
  src="https://www.youtube.com/embed/M7lc1UVf-VE?autoplay=1&origin=http://example.com"
  frameborder="0"></iframe>`

Reference  [https://drive.google.com/file/d/1L8cn_gbyeUvPSuSMSD4lBz83cCmBBeuA/view?usp=sharing](https://drive.google.com/file/d/1L8cn_gbyeUvPSuSMSD4lBz83cCmBBeuA/view?usp=sharing)
(Note, in this example  uitype 'photo'  is described for example, not YouTube )
