## Hanging Bottom Frame Expand - Desktop
```html
<center>
<style>   
    #image_HBF {
        position: fixed;
        width: 980px;
        height: 50px;
        margin: auto;
        bottom: 0%;
        cursor: pointer;
        z-index: 999;
    }
	/*
	#page {
		width: 0px auto;
		margin: 0px auto;
		padding: 20px 0px 20px 0px;
		background: rgba(0,0,0,0.3);
		justify-content: center;
	}
	*/
	
    #small {
        position: fixed;
        width: 100%;
        height: 100%;
        margin: auto;
        top: 0%;
        bottom: 0%;
        display: none;
        cursor: pointer;
        z-index: 999;
        background: url(http://storage.static6.com/Sales/Bukalapak/190216/bg.gif) no-repeat center center fixed;	
    }
    
    #close_btn {
        display: inline-block;
        width: 29px;
        height: 23px;
        position: absolute;
        top: 0px;
        right: 0px;
        background: url(http://preview.kmkonline.co.id/banners/otp_sto/close.gif);
		z-index: 10;
    }
    
    #video_center_outside {
        position: relative;
        display: flex;
        alignt: center;
        justify-content: center;
        align-items: center;
        height: 105vh;
}

</style>

<div id="auto_close_x">
	<div id="small">
		<div id="close_btn"></div>
		<div id="clickable">
			<div id="video_center_outside">
				<!--Video-->
				<iframe src="http://storage.static6.com/Sales/Bukalapak/190216/vy3.html" width="755" height="422" scrolling="no" frameborder="0"></iframe>
				
			</div>
		</div>
	
	</div> 
</div>	

<div id="image_HBF">
	
<a target="_blank" style="display:block; position:absolute; width:300px; height:250px; cursor:pointer; z-index:1;" href="%%CLICK_URL_UNESC%%https://www.bukalapak.com/?utm_source=google&utm_medium=cpc&utm_campaign=0000_Nama%20situs&utm_content=&utm_term=bukalapak&gclid=Cj0KEQiA6IC2BRDcjPrjm_istoUBEiQASrLz1sd1lXlDFJDJsTucMUznPCpT7OKtlRadM7kqwTVz4poaAije8P8HAQ"></a>
    <iframe frameBorder="0" src="http://storage.static6.com/Sales/Bukalapak/190216/hbf.html" width="980px" height="50px"></iframe>
</div>


<script type="text/javascript">
  
    $(document).ready(function() {
      var click_tag = 'https://www.bukalapak.com/?utm_source=google&utm_medium=cpc&utm_campaign=0000_Nama%20situs&utm_content=&utm_term=bukalapak&gclid=Cj0KEQiA6IC2BRDcjPrjm_istoUBEiQASrLz1sd1lXlDFJDJsTucMUznPCpT7OKtlRadM7kqwTVz4poaAije8P8HAQ';
      var click_tag_hanging ='https://www.bukalapak.com/?utm_source=google&utm_medium=cpc&utm_campaign=0000_Nama%20situs&utm_content=&utm_term=bukalapak&gclid=Cj0KEQiA6IC2BRDcjPrjm_istoUBEiQASrLz1sd1lXlDFJDJsTucMUznPCpT7OKtlRadM7kqwTVz4poaAije8P8HAQ';
        $('#clickable').click(function(){
          window.open(click_tag,'_blank');
        });
      $('#image_HBF').click(function(){
        console.log("clicked");
          window.open(click_tag_hanging,'_blank');
        return false;
        });
      
        $('#image_HBF').show(0);
        $("#small").insertBefore($("footer"));
      
        $('#image_HBF').hover(function() {
         function displayFull(){
        $('#image_HBF').hide();
        $('#small').show();
            player.playVideo();
         }
          setTimeout(displayFull, 1000);
        });
      
        $('#small #close_btn').click(function() {
          $('#small').hide();
          $('#image_HBF').show();
          player.pauseVideo();
        });
    });
	
	
	$(document).ready(function() {
			$('#auto_close_x').delay(2000).fadeOut('slow');
		});
	
</script>

<!--View Tracking Image-->
<img src="%i%h/dot.gif" style="display:none;"/>
<!--View Tracking Image-->

</center>
```