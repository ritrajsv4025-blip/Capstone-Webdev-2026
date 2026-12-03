<html>
<head>
<title>Foodie - Food Delivery App</title>
<style>
 * { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: Arial, sans-serif; background: white; color: #222; }
a { text-decoration: none; color: inherit; }
ul { list-style: none; }
.container { width: 90%; max-width: 1000px; margin: 0 auto; }

#sv{
  border-radius: 15px;
  height: 100px;
  width: 80px;
  border: solid darkgreen 3px;
}
#sv1{
  border-radius: 15px;
  height: 100px;
  width: 80px;
  border: solid darkgreen 3px;
}
#sv2{
  border-radius: 15px;
  height: 100px;
  width: 80px;
  border: solid darkgreen 3px;
}
header { display: flex; justify-content: space-between; align-items: center; width: 90%; max-width: 1000px; margin: 0 auto; padding: 15px 0; }
.logo { font-size: 24px; font-weight: bold; color: green; }
nav ul { display: flex; gap: 20px; font-size: 13px; color: gray; }
nav a:hover { color: green; }
.btn { background: green; color: white; border: none; padding: 9px 18px; border-radius: 20px; font-size: 13px; font-weight: bold; cursor: pointer; display: inline-block; }
.btn:hover { background: darkgreen; }
.btn-outline { background: white; color: green; border: 2px solid green; }
.btn-outline:hover { background: #e8f7ee; }

.doom{
  border-radius: 20px;
  width: 120px;
  height: 100px;
}

.hero { background: #e8f7ee; padding: 30px 0 20px; }
.hero .container { display: flex; justify-content: space-between; align-items: center; gap: 20px; }
.hero h1 { font-size: 36px; margin-bottom: 12px; }
.hero p { font-size: 14px; color: gray; margin-bottom: 18px; max-width: 400px; }
.picture { background: #d9f2e1; border-radius: 15px; display: flex; align-items: center; justify-content: center; gap: 8px; }
.icon { width: 90px; height: 90px; }
.hero .picture { width: 270px; height: 150px; }
.hero .icon { width: 80px; height: 80px; }
.search { display: flex; gap: 10px; background: white; padding: 12px; border-radius: 10px; width: 90%; max-width: 700px; margin: 25px auto 0; }
.search input, .search select { flex: 1; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 13px; }


.block { padding: 30px 0; }
h2 { font-size: 20px; margin-bottom: 18px; }
.gray { background: #f5f5f5; }
.green-bg { background: #e8f7ee; }


.categories { display: grid; grid-template-columns: repeat(6, 1fr); gap: 15px; }
.category { background: white; border: 1px solid #ddd; border-radius: 10px; text-align: center; padding: 15px 5px; font-size: 13px; color: gray; }
.category 
.icon { width: 90px; height: 90px; display: flex; margin: 0 auto 5px; border-radius: 10px; border: solid darkgreen; }


.restaurants { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; }
.restaurant { background: #f5f5f5; border-radius: 10px; overflow: hidden; font-size: 13px; color: gray; }
.restaurant .picture { height: 90px; border-radius: 0; }
.restaurant .info { padding: 10px; }
.restaurant h3 { font-size: 15px; color: #222; }
.restaurant b { color: green; }
#superhero1{
  border-radius:50% ;
  width: 60px; height: 60px

}
#superhero2{
  border-radius:50% ;
  width: 60px; height: 60px

}
#superhero3{
  border-radius:50% ;
  width: 60px; height: 60px

}
.offers { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; }
.offer { background: white; border-radius: 10px; padding: 15px; display: flex; align-items: center; gap: 12px; font-size: 13px; font-weight: bold; }
.offer .icon { width: 40px; height: 40px; flex-shrink: 0; }


.reviews { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; }
.review { background: #e8f7ee; border-radius: 12px; padding: 18px; text-align: center; font-size: 13px; }
.face { width: 60px; height: 60px; border-radius: 50%; background: green; color: white; font-weight: bold; font-size: 18px; display: flex; align-items: center; justify-content: center; margin: 0 auto; }
.stars { color: green; margin: 5px 0 10px; }
.review p { color: gray; margin-bottom: 10px; }


footer { background: green; color: white; text-align: center; font-size: 13px; padding: 20px; }
footer ul { display: flex; justify-content: center; gap: 20px; margin-bottom: 8px; }


@media (max-width: 900px) {
  .restaurants { grid-template-columns: repeat(2, 1fr); }
  .categories { grid-template-columns: repeat(3, 1fr); }
}

@media (max-width: 700px) {
  header, .hero .container, .search { flex-direction: column; text-align: center; }
  .hero .picture { width: 100%; }
  .offers, .reviews { grid-template-columns: 1fr; }
  nav ul { flex-wrap: wrap; justify-content: center; }
}
</style>
</head>
<body>

<header>
  <a class="logo" href="#">Foodie</a>
  <nav>
    <ul>
      <li><a href="#categories">Categories</a></li>
      <li><a href="#restaurants">Restaurants</a></li>
      <li><a href="#offers">Offers</a></li>
      <li><a href="#reviews">Testimonials</a></li>
      <li><a href="#">App</a></li>
    </ul>
  </nav>
  <div>
    <a class="btn btn-outline" href="#">Login</a>
    <a class="btn" href="#">Sign Up</a>
  </div>
</header>

<main>
  <div class="hero">
    <div class="container">
      <div>
        <h1>Delicious food,<br>delivered to you</h1>
        <p>Order from your favorite restaurants and get your meal delivered fast, fresh, and hot. Discover the best food in your city with Foodie!</p>
        <a class="btn" href="#restaurants">Order Now</a>
      </div>
      <div class="picture"><img id="sv" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQLQVoaAm25yCJUWh7mCYxSLu9dF6G0p9jHOwz_rsWeDQ&s=10" alt="Burger"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ_4aGn1VO584EPbMq-rpavYLrYDRt71DqO9uQioHpGyQ&s=10" id="sv1" alt="Pizza"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQUuIpps3BZ4Po0NXF3I1hnvpPSooEMuaq3syE5-w841Q&s=10" id="sv2" alt="Sushi"></div>
    </div>
    <form class="search">
      <input type="text" placeholder="Enter your location" required>
      <select>
        <option>All Categories</option>
        <option>Pizza</option>
        <option>Burgers</option>
        <option>Sushi</option>
        <option>Indian</option>
        <option>Chinese</option>
        <option>Desserts</option>
      </select>
      <button class="btn" type="submit">Search</button>
    </form>
  </div>

  <div id="categories" class="block gray">
    <div class="container">
      <h2>Browse by Category</h2>
      <div class="categories">
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRDduFw54H5IFfFDvng4Wws96yenR9yx_DZ0PFSul8mKg&s" alt="Pizza">Pizza</div>
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ99CL3ZFv2IX_hhVTxMA720lPcY_265CDI9AgdZzYvfw&s=10" alt="Burger">Burgers</div>
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSrzNku4X_Rr_KhUW66FLH0Pjxzcb5uAtQDCxZ6tMoRcg&s=10" alt="Sushi">Sushi</div>
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSZBvkW2YQQjtDWzTT4Dxcw9wt4KI5mW2UmsuT5l3QUCA&s=10" alt="Sandwich">Sandwish</div>
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS9MYJAnjkrGBUV_p03HpKOE0Y-p4Rofcu-FCjL-d-tkQ&s=10" alt="Noodles">Korean</div>
        <div class="category"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcScnbUHdkLrQC_KMk8r6VPOshp16sNF1ykIka3JP-VWjg&s=10" alt="Dessert">Desserts</div>
      </div>
    </div>
  </div>

  <div id="restaurants" class="block">
    <div class="container">
      <h2>Featured Restaurants</h2>
      <div class="restaurants">
        <div class="restaurant">
          <div class="picture"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRDduFw54H5IFfFDvng4Wws96yenR9yx_DZ0PFSul8mKg&s" alt="Pizza"></div>
          <div class="info"><h3>Pizza Palace</h3>Pizza, Italian<br><b>★ 4.8</b></div>
        </div>
        <div class="restaurant">
          <div class="picture"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ99CL3ZFv2IX_hhVTxMA720lPcY_265CDI9AgdZzYvfw&s=10" alt="Burger"></div>
          <div class="info"><h3>Burger Hub</h3>Burgers, Fast Food<br><b>★ 4.6</b></div>
        </div>
        <div class="restaurant">
          <div class="picture"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSrzNku4X_Rr_KhUW66FLH0Pjxzcb5uAtQDCxZ6tMoRcg&s=10" alt="Sushi"></div>
          <div class="info"><h3>Sushi World</h3>Sushi, Japanese<br><b>★ 4.7</b></div>
        </div>
        <div class="restaurant">
          <div class="picture"><img class="icon" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSAiaj-Pq24FtJamyPfXEwJf-u9ienqxUJzhG4X2a3FKA&s=10" alt="Curry"></div>
          <div class="info"><h3>Spice Route</h3>Indian, Curry<br><b>★ 4.5</b></div>
        </div>
      </div>
    </div>
  </div>

  <div id="offers" class="block green-bg">
    <div class="container">
      <h2>Promo Offers</h2>
      <div class="offers">
        <div class="offer"><img class="doom" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSxXF_PZvwqHmf8_XG_7_OeyzlJFLVxiscZW3sqbZpYbA&s=10" alt="Dessert">Get 30% OFF on your first order!</div>
        <div class="offer"><img class="doom" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSAiaj-Pq24FtJamyPfXEwJf-u9ienqxUJzhG4X2a3FKA&s=10" alt="Curry">Free delivery on orders above $20</div>
        <div class="offer"><img class="doom" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCeETcWTTuLGgklDHyJqDKBzIRVPSaz8Xd-xo5qesrVw&s=10" alt="Burger">Buy 1 Get 1 Free on Burgers every Friday</div>
      </div>
    </div>
  </div>

  <div id="reviews" class="block">
    <div class="container">
      <h2>What Our Customers Says:-) </h2>
      <div class="reviews">
        <div class="review">
          <div class="face"><img id="superhero3" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQGYvT9-NHH8U-o82STmGD1wT9DGd45lMa-EmqRFTRrMg&s" alt="yogi"></div>
          <div class="stars">★★★★★</div>
          <p>"Foodie makes ordering food so easy and quick! The delivery is always on time and the food is hot."</p>
          <b>Yogi Adityanath.</b>
        </div>
        <div class="review">
          <div class="face"><img id="superhero1" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSydE5_C6oF1-tsems0JZg1k_VWM8wf49pdrbyFfFcLqw&s=10" alt="goat"></div>
          <div class="stars">★★★★★</div>
          <p>"Great selection of restaurants and amazing offers. Highly recommend to all food lovers!"</p>
          <b>Virat Kohli.</b>
        </div>
        <div class="review">
          <div class="face"><img id="superhero3" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTFi3pTHR_QQcNx_YdHqfyIyvWH0ae-E3cuzOik8t17Gg&s=10" alt="Doomsday"></div>
          <div class="stars">★★★★★</div>
          <p>"The app is super user-friendly and the customer support is fantastic. Love Foodie!"</p>
          <b>Dr. Doom.</b>
        </div>
      </div>
    </div>
  </div>
</main>

<footer>
  <ul>
    <li><a href="#">Contact</a></li>
    <li><a href="#">Instagram</a></li>
    <li><a href="#">Facebook</a></li>
  </ul>
   2026 Foodie. All rights reserved.
</footer>

</body>
</html>
