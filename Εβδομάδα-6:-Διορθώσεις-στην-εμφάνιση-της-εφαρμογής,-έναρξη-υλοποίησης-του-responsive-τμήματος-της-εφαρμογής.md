#Διορθώσεις στην εμφάνιση της εφαρμογής, έναρξη υλοποίησης του responsive τμήματος της εφαρμογής
30/09/2015 - 06/10/2015
***
Αυτή την εβδομάδα έγιναν προσθήκες για τη καλύτερη λειτουργία της εφαρμογής σε μικρές συσκευές. Λόγω της διαφορετικής δομής κάθε σελίδας έπρεπε οι αλλαγές να γίνουν ξεχωριστά για κάθε σελίδα. 

##Index.html
Μέχρι το μέγεθος των 480px (κινητά) η εφαρμογή διατηρεί την ίδια μορφή με δυνατότητα οριζόντιου scroll. 

###1400 px  
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/1400px_site.jpg?raw=true)

###1200 px  
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/1200px_site.jpg?raw=true)

###720 px    
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/720px_site.jpg?raw=true)

###417 px  
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/417px_site.jpg?raw=true)

Στα κινητά η μορφή αλλάζει εντελώς με τους κόμβους να στοιβάζονται ο ένας πάνω στον άλλο. Για να εμφανίζονται οι κόμβοι στο κατάλληλο σημείο (κάτω από το κόμβο που άνοιξε ο χρήστης) πρέπει να γίνει δυναμική εμφώλευση των στηλών που περιέχουν τους κόμβους.  

```javascript
 startLoading('#' + next_rank+'>div');
        if ($(window).width() <= 480) {
            console.log($(this).parent().parent().parent())
            var mobilePlace = $(this).parent().parent().parent();
            var contents = $("#" + next_rank).detach();
            mobilePlace.after(contents);
        }
```
Η μετατροπή αυτή πρέπει να γίνεται και κάθε φορά που γίνεται αυξομείωση του μεγέθους του παραθύρου του browser για όλες τις στήλες με τους κόμβους.  

```javascript 

        function ChangeDiv(width){
		
        if (width <= 480) {
		
		//put img in button
		 $( ".thumbnail>img" ).wrap( '<button class="btn btn-info details" data-target="#myModal" data-toggle="modal" type="button"> </button>');

		var contents='';
        $(".glyphicon-menu-right").addClass("glyphicon-plus-sign");
        $(".glyphicon-menu-right").removeClass("glyphicon-menu-right");

        if( $('#kingdom').find('.selected').length){

        contents=$('#phylum').detach();
        $('#kingdom').find('.selected').after(contents);
        }
        if( $('#phylum').find('.selected').length){
        contents=$('#class').detach();
        $('#phylum').find('.selected').after(contents);
        }

        if( $('#class').find('.selected').length){
        contents=$('#order').detach();
        $('#class').find('.selected').after(contents);
        }

        if( $('#order').find('.selected').length){
        contents=$('#family').detach();
        $('#order').find('.selected').after(contents);
        }

        if( $('#family').find('.selected').length){
        contents=$('#genus').detach();
        $('#family').find('.selected').after(contents);
        }
        if( $('#genus').find('.selected').length){
        contents=$('#species').detach();
        $('#genus').find('.selected').after(contents);
        }

        } else {
//remove img from button
$( "button>.img-rounded" ).unwrap();

        $(".glyphicon-plus-sign").addClass("glyphicon-menu-right");
        $(".glyphicon-plus-sign").removeClass("glyphicon-plus-sign");

        contents=$('#phylum').detach();        
        $('#tree_container').children('.col-sm-1:nth-child(1)').after(contents)

        contents=$('#class').detach();
        $('#tree_container').children('.col-sm-1:nth-child(2)').after(contents)

        contents=$('#order').detach();
        $('#tree_container').children('.col-sm-1:nth-child(3)').after(contents)
        contents=$('#family').detach();
        $('#tree_container').children('.col-sm-1:nth-child(4)').after(contents)

        contents=$('#genus').detach();
        $('#tree_container').children('.col-sm-1:nth-child(5)').after(contents)

        contents=$('#species').detach();
        $('#tree_container').children('.col-sm-1:nth-child(6)').after(contents)

        }
        }

        $(function() {
        $('button').prop('disabled', false);

        $('.caption p').quickfit();
        });

        $(function () {
        var onLoadWidth = $(window).width();
        ChangeDiv(onLoadWidth);
        $(window).resize(function () {
        var resizeWidth = $(window).width();
        ChangeDiv(resizeWidth);
        });
        })
```
Η συνάρτηση quickfit(); συρρικνώνει τους τίτλους των κόμβων προκειμένου να χωράνε στα divs τους χωρίς να χρειάζεται να γίνεται αναδίπλωση. Στα κινητά αλλάζει και το γραφικό του κουμπιού για το άνοιγμα.  

Όταν ο χρήστης επιλέξει ένα κόμβο, αφαιρείται η κλάση selected αν υπάρχει σε κάποιο κόμβο της ίδιας στήλης και προστίθεται στο κόμβο που άνοιξε ο χρήστης.  
```javascript
function selectRank(button, rank) {
    $('#' + rank + ' .thumbnail').removeClass('selected');
    button.closest('.thumbnail').addClass('selected');
}
```
Προστέθηκε γραφικό που εμφανίζεται ενώ φορτώνει το περιεχόμενο των στηλών. 
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/loading.jpg?raw=true)  
```javascript
function startLoading(container) {
    $(container).after(
        "<span><span class='glyphicon glyphicon-refresh glyphicon-refresh-animate'></span> Loading...</span>"
    );
}

function stopLoading(container) {
  
	 $(container).next("span").remove();
}
```
Οι εικόνες λαμβάνονται σε δύο μεγέθη, 200px για τις μικρογραφίες και 300px για το παράθυρο με τις λεπτομέρειες για εξοικονόμηση χώρου και bandwidth (λόγω του μεγάλου πλήθους των εικόνων).

```javascript
function shrinkImg200(thumb_url) {
    var shrinkedImg = thumb_url.replace('width=300', 'width=200');
    return shrinkedImg;
}

function getImg300(thumb_url) {
        var bigImg = thumb_url.replace('width=200', 'width=300');
        return bigImg;
    }
```

###Λεπτομέρειες    
Το παράθυρο των λεπτομερειών υλοποιήθηκε τελικά με modal παράθυρο του bootstrap για να μη χρησιμοποιηθεί επιπλέον plugin.  

![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/details.jpg?raw=true)

##Article.html  
Η σελίδα με το άρθρο της wikipedia έγινε responsive με τη βοήθεια κλάσεων του bootstrap και μιας συνάρτησης javascript που μετακινούν τις στήλες όταν γίνεται αυξομείωση του μεγέθους της οθόνης. 
```javascript
  <div class="container-fluid" id="article_container">
            <div class="row row-margin" id="titleRow">
                <div class="col-lg-2 col-md-2 col-sm-2 hidden-xs text-center">
                    <a href="javascript:goBack()">Επιστροφή</a>
                </div>
                <div class="col-lg-8 col-md-8 col-sm-8 text-center">
                    <h1 id="title"></h1>
                </div>
                <div class="col-lg-2 col-md-2 col-sm-2 text-center" id=
                "wikiColumn">
                    <a href="#" id="wikiLink" target="_blank">Σελίδα της
                    wikipedia</a>
                </div>
            </div>
            <div class="row">
                <div class=
                "col-lg-2 col-lg-push-10 col-md-3 col-md-push-9 col-sm-6">
                    <div id="custom_info" style="word-wrap: break-word;"></div>
                </div>
                <div class=
                "col-lg-2 col-lg-pull-2 hidden-md col-sm-6 text-center" id=
                "statisticsCol">
                    <table class="table" id="statistics">
                        <tr>
                            <td id="totalNumber"></td>
                        </tr>
                        <tr>
                            <td>
                                <canvas height="190px" id="myChart" width=
                                "190px"></canvas>
                            </td>
                        </tr>
                        <tr>
                            <td id="current"></td>
                        </tr>
                    </table>
                </div>
                <div class=
                "col-lg-8 col-lg-pull-2 col-md-9 col-md-pull-3 col-sm-12">
                    <div id="article"></div>
                </div>
            </div>
        </div>

 function ChangeDiv(width){
        if (width < 1200 && width > 992) {

        $("#custom_info").after($("#statistics"));
        } else {

        $("#statistics").appendTo($("#statisticsCol"));
        }
        }

        $(function () {
        var onLoadWidth = $(window).width();
        ChangeDiv(onLoadWidth);
        $(window).resize(function () {
        var resizeWidth = $(window).width();
        ChangeDiv(resizeWidth);
        });
        })
```
Αυτή είναι η εμφάνιση της σελίδας σε μεγάλες οθόνες.  
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/article_small.jpg?raw=true)
Όταν η οθόνη είναι ανάμεσα από 992 και 1200 pixels, εμφανίζονται πρώτα οι δύο στήλες με πληροφορίες και μετά το κείμενο.  
![](https://github.com/ellak-monades-aristeias/BioTaxonomy/blob/wireframes/article_big.jpg?raw=true)
Στα κινητά εμφανίζεται πρώτα το infobox μιας και είναι η πιο σημαντική πληροφορία. 


