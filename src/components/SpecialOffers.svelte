<script>
  const homes = [
    {
      id: 1,
      image: 'design/special-offers/assets/offer-QS-1209.png',
      alt: 'Quayside, floor 12 interior',
      location: 'Quayside, floor 12',
      specs: '2 bedrooms, 58.1 m²',
      details: 'Water side, no balcony',
      price: '£361,800',
      oldPrice: '£389,000'
    },
    {
      id: 2,
      image: 'design/special-offers/assets/offer-CH-907.png',
      alt: 'Crane House, floor 9 interior',
      location: 'Crane House, floor 9',
      specs: '2 bedrooms, 58.4 m²',
      details: 'North-west corner, balcony over the courtyard',
      price: '£311,100',
      oldPrice: '£334,500'
    },
    {
      id: 3,
      image: 'design/special-offers/assets/offer-YD-708.png',
      alt: 'Yard, floor 7 interior',
      location: 'Yard, floor 7',
      specs: '2 bedrooms, 70.3 m²',
      details: 'South-east corner, balcony over the courtyard',
      price: '£339,900',
      oldPrice: '£365,500'
    },
    {
      id: 4,
      image: 'design/special-offers/assets/offer-TR-609.png',
      alt: 'Terrace, floor 6 interior',
      location: 'Terrace, floor 6',
      specs: '2 bedrooms, 74.8 m²',
      details: 'Old town side, balcony facing the old town',
      price: '£382,200',
      oldPrice: '£411,000'
    }
  ];
</script>

<section class="special-offers" id="special-offers">
  <div class="container">
    <div class="header">
      <h2 class="title">Special offers</h2>
      <p class="subtitle">
        Four homes at 7% off the list price<br>
        until 31 December.
      </p>
    </div>

    <div class="grid">
      {#each homes as homes (homes.id)}
        <article class="card">
          <div class="image-wrapper">
            <img
              src={homes.image}
              alt={homes.alt}
            />
          </div>

          <div class="info">
            <p class="location">{homes.location}</p>
            <h3 class="specs">{homes.specs}</h3>
            <p class="details">{homes.details}</p>

            <div class="prices">
              <span class="current-price">{homes.price}</span>
              <span class="old-price">{homes.oldPrice}</span>
            </div>

            <!-- ЗАМЕНИТЬ ССЫЛКУ -->
            <a class="cta-link" href="#link" on:click|preventDefault={openCallback}>Book a viewing</a>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>


<style>
  .special-offers {
    
  }

  .container {
    max-width: 1360px;
    margin: 0 auto;
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 32px;
  }

  .title {
    font-size: 46px;
  }

  .subtitle {
    font-size: 16px;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 24px;
  }

  .card {
    display: flex;
    flex-direction: column;
  }

  .image-wrapper {
    width: 100%;
    margin-bottom: 32px;
    aspect-ratio: 4 / 5;
  }

  .image-wrapper img {
    width: 100%;
    height: 100%;
    display: block;
  }

   .info {
    display: flex;
    flex-direction: column;
  }

  .location {
    font-size: 13px;
    color: #6b6763;
  }

  .specs {
    font-size: 18px;
    color: #333231;
  }

  .details {
    font-size: 13px;
    color: #6b6763;
  }

  .prices {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 14px;
  }

  .current-price {
    font-size: 18px;
    font-weight: 500;
    color: #333231;
  }

  .old-price {
    font-size: 13px;
    color: #6b6763;
  }

  .cta-link {
    font-size: 14px;
    color: #333231;
  }
</style>