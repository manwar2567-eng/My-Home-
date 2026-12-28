
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10243b">
<title>MY HOME | Find a Home in Al Ain</title>

<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f7fa;color:#17283e}
header{background:#10243b;color:white;padding:20px 6%;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px}
.logo{font-size:27px;font-weight:800;letter-spacing:1px}
.logo span{color:#e8b85c}
select,input,textarea{font:inherit}
header select{padding:10px;border-radius:8px}
.hero{padding:55px 6%;background:linear-gradient(120deg,#10243b,#234c70);color:white}
.hero h1{font-size:36px;margin:0 0 12px}
.hero p{color:#dce6ef}
.search{background:white;padding:18px;border-radius:14px;display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:25px}
.search select,.search button{padding:13px;border:1px solid #ddd;border-radius:8px;min-width:0}
button{cursor:pointer}
.primary{background:#d8a94f;color:#14263a;border:0;font-weight:bold}
section{padding:30px 6%}
h2{margin-top:0}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.category{background:white;border-radius:12px;padding:22px;text-align:center;box-shadow:0 3px 15px #0000000a}
.category b{display:block;margin-top:8px}
.listings{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:20px}
.card{background:white;border-radius:14px;overflow:hidden;box-shadow:0 4px 18px #0000000c}
.card img{width:100%;height:175px;object-fit:cover}
.card-content{padding:16px}
.price{font-size:21px;font-weight:bold;color:#183d5d}
.tag{font-size:12px;background:#edf2f7;padding:5px 9px;border-radius:20px}
.card button{padding:11px;border-radius:8px;width:100%;margin-top:12px}
.form-box{background:white;border-radius:14px;padding:22px;max-width:650px;margin:auto}
.form-box input,.form-box select,.form-box textarea{width:100%;padding:13px;margin:7px 0 14px;border:1px solid #ddd;border-radius:8px}
.form-box button{padding:14px;border-radius:8px;width:100%}
footer{background:#10243b;color:#dce6ef;padding:30px 6%;text-align:center}
.note{font-size:13px;color:#6b7280}
@media(max-width:600px){
.hero h1{font-size:28px}
.search{grid-template-columns:1fr}
.categories{grid-template-columns:1fr}
header{padding:17px 5%}
}
</style>
</head>

<body>

<header>
  <div class="logo">MY <span>HOME</span></div>
  <select id="language" onchange="changeLanguage()">
    <option value="en">English</option>
    <option value="ur">اردو</option>
    <option value="ar">العربية</option>
    <option value="hi">हिन्दी</option>
  </select>
</header>

<div class="hero">
  <h1 id="heading">Find Your Perfect Home</h1>
  <p id="subtitle">Discover rooms, bed spaces and apartments in Al Ain.</p>

  <div class="search">
    <select id="type">
      <option value="">All accommodation</option>
      <option>Private Room</option>
      <option>Bed Space</option>
      <option>Apartment</option>
    </select>

    <select id="area">
      <option value="">All Al Ain areas</option>
      <option>Hili</option>
      <option>Sanaiya</option>
      <option>Central District</option>
      <option>Al Jimi</option>
      <option>Zakher</option>
      <option>Al Mutarad</option>
      <option>Other Al Ain areas</option>
    </select>

    <button class="primary" onclick="searchHomes()" id="searchBtn">Search Homes</button>
  </div>
</div>

<section>
  <h2 id="categoriesTitle">Find accommodation</h2>
  <div class="categories">
    <div class="category">🛏️<b>Private Rooms</b></div>
    <div class="category">👥<b>Bed Spaces</b></div>
    <div class="category">🏠<b>Apartments</b></div>
  </div>
</section>

<section>
  <h2 id="resultsTitle">Available listings</h2>
  <div class="listings" id="listings"></div>
  <p class="note" id="empty"></p>
</section>

<section id="advertise">
  <div class="form-box">
    <h2 id="postTitle">Advertise Your Property</h2>
    <p id="postSubtitle">Have a room or apartment? Add your listing.</p>

    <form id="listingForm">
      <label>Property type</label>
      <select id="newType" required>
        <option>Private Room</option>
        <option>Bed Space</option>
        <option>Apartment</option>
      </select>

      <label>Area in Al Ain</label>
      <input id="newArea" placeholder="e.g. Hili, Sanaiya, Al Jimi" required>

      <label>Monthly rent (AED)</label>
      <input id="newPrice" type="number" min="1" placeholder="e.g. 1000" required>

      <label>Short description</label>
      <textarea id="newDescription" rows="3" placeholder="Describe the accommodation" required></textarea>

      <label>Photo URL (optional)</label>
      <input id="newImage" type="url" placeholder="Paste a photo link">

      <label>Advertiser name</label>
      <input id="newName" placeholder="Your name" required>

      <label>WhatsApp number (with country code)</label>
      <input id="newPhone" type="tel" placeholder="e.g. 9715XXXXXXXX" required>

      <label>
        <input type="checkbox" id="permission" required>
        I confirm I am authorized to advertise this accommodation and the details are accurate.
      </label>

      <button class="primary" type="submit" id="postButton">Submit Listing</button>
    </form>
    <p class="note">Prototype: listings are saved only on this device. They are not published to other users yet. Listings must be reviewed before public launch.</p>
    <p id="formMessage"></p>
  </div>
</section>

<footer>
  <div class="logo">MY <span>HOME</span></div>
  <p>Find your place in Al Ain.</p>
  <p>English | اردو | العربية | हिन्दी</p>
  <p class="note">MY HOME is a property discovery platform, not a landlord or rental agent.</p>
</footer>

<script>
const translations = {
 en:{
  heading:"Find Your Perfect Home",
  subtitle:"Discover rooms, bed spaces and apartments in Al Ain.",
  search:"Search Homes",categories:"Find accommodation",
  results:"Available listings",post:"Advertise Your Property",
  postSub:"Have a room or apartment? Add your listing.",
  submit:"Submit Listing",empty:"No matching listings yet. Try another search."
 },
 ur:{
  heading:"اپنا پسندیدہ گھر تلاش کریں",
  subtitle:"العین میں کمرے، بیڈ اسپیس اور اپارٹمنٹس تلاش کریں۔",
  search:"گھر تلاش کریں",categories:"رہائش تلاش کریں",
  results:"دستیاب اشتہارات",post:"اپنی پراپرٹی کا اشتہار دیں",
  postSub:"کمرہ یا اپارٹمنٹ ہے؟ اپنا اشتہار شامل کریں۔",
  submit:"اشتہار جمع کریں",empty:"ابھی کوئی اشتہار موجود نہیں۔"
 },
 ar:{
  heading:"اعثر على منزلك المثالي",
  subtitle:"اكتشف الغرف والمساحات المشتركة والشقق في العين.",
  search:"ابحث عن منزل",categories:"ابحث عن سكن",
  results:"الإعلانات المتاحة",post:"أعلن عن عقارك",
  postSub:"هل لديك غرفة أو شقة؟ أضف إعلانك.",
  submit:"إرسال الإعلان",empty:"لا توجد إعلانات مطابقة حالياً."
 },
 hi:{
  heading:"अपना सही घर खोजें",
  subtitle:"अल ऐन में कमरे, बेड स्पेस और अपार्टमेंट खोजें।",
  search:"घर खोजें",categories:"आवास खोजें",
  results:"उपलब्ध विज्ञापन",post:"अपनी प्रॉपर्टी का विज्ञापन दें",
  postSub:"कमरा या अपार्टमेंट है? अपना विज्ञापन जोड़ें।",
  submit:"विज्ञापन भेजें",empty:"अभी कोई मेल खाता विज्ञापन नहीं है।"
 }
};

let homes = JSON.parse(localStorage.getItem("myHomeListings") || "[]");

function changeLanguage(){
 const lang=document.getElementById("language").value;
 const t=translations[lang];
 document.documentElement.lang=lang;
 document.documentElement.dir=(lang==="ur"||lang==="ar")?"rtl":"ltr";
 heading.textContent=t.heading;
 subtitle.textContent=t.subtitle;
 searchBtn.textContent=t.search;
 categoriesTitle.textContent=t.categories;
 resultsTitle.textContent=t.results;
 postTitle.textContent=t.post;
 postSubtitle.textContent=t.postSub;
 postButton.textContent=t.submit;
 empty.textContent=t.empty;
}

function searchHomes(){
 const type=document.getElementById("type").value;
 const area=document.getElementById("area").value.toLowerCase();
 const filtered=homes.filter(h=>
  (!type||h.type===type)&&
  (!area||h.area.toLowerCase().includes(area))
 );
 render(filtered);
}

function render(items=homes){
 const container=document.getElementById("listings");
 container.innerHTML="";
 document.getElementById("empty").textContent=
  items.length?"":"No listings yet. Be the first to advertise your property.";

 items.forEach(h=>{
  const card=document.createElement("div");
  card.className="card";

  const img=document.createElement("img");
  img.src=h.image||"https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=700";
  img.alt="Accommodation photograph";
  card.appendChild(img);

  const content=document.createElement("div");
  content.className="card-content";

  const title=document.createElement("h3");
  title.textContent=h.type;
  content.appendChild(title);

  const price=document.createElement("div");
  price.className="price";
  price.textContent="AED "+h.price+" / month";
  content.appendChild(price);

  const location=document.createElement("p");
  location.textContent="📍 "+h.area;
  content.appendChild(location);

  const description=document.createElement("p");
  description.textContent=h.description;
  content.appendChild(description);

  const status=document.createElement("span");
  status.className="tag";
  status.textContent="Pending public verification";
  content.appendChild(status);

  if(h.phone){
   const contact=document.createElement("button");
   contact.className="primary";
   contact.textContent="Contact on WhatsApp";
   contact.onclick=()=>window.open(
    "https://wa.me/"+h.phone.replace(/\D/g,""),"_blank"
   );
   content.appendChild(contact);
  }

  card.appendChild(content);
  container.appendChild(card);
 });
}

document.getElementById("listingForm").addEventListener("submit",function(e){
 e.preventDefault();

 const home={
  id:Date.now(),
  type:document.getElementById("newType").value,
  area:document.getElementById("newArea").value.trim(),
  price:Number(document.getElementById("newPrice").value),
  description:document.getElementById("newDescription").value.trim(),
  image:document.getElementById("newImage").value.trim(),
  name:document.getElementById("newName").value.trim(),
  phone:document.getElementById("newPhone").value.trim()
 };

 if(!/^\+?[0-9\s-]{8,18}$/.test(home.phone)){
  document.getElementById("formMessage").textContent="Please enter a valid phone number.";
  return;
 }

 homes.unshift(home);
 localStorage.setItem("myHomeListings",JSON.stringify(homes));
 document.getElementById("formMessage").textContent=
  "Saved on this device only. Public publishing is not connected yet.";
 this.reset();
 render();
});

render();
changeLanguage();
</script>

</body>
</html>
