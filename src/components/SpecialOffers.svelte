<script>
  const discount = 0.07; // Скидка 7%
  const formatPrice = (num) => '£' + num.toLocaleString('en-GB');

  const rawHomes = [
    {
      id: 1,
      image: 'design/special-offers/assets/offer-QS-1209.png',
      alt: 'Quayside, floor 12 interior',
      location: 'Quayside, floor 12',
      specs: '2 bedrooms, 58.1 m²',
      details: 'Water side, no balcony',
      listPrice: 389000
    },
    {
      id: 2,
      image: 'design/special-offers/assets/offer-CH-907.png',
      alt: 'Crane House, floor 9 interior',
      location: 'Crane House, floor 9',
      specs: '2 bedrooms, 58.4 m²',
      details: 'North-west corner, balcony over the courtyard',
      listPrice: 334500
    },
    {
      id: 3,
      image: 'design/special-offers/assets/offer-YD-708.png',
      alt: 'Yard, floor 7 interior',
      location: 'Yard, floor 7',
      specs: '2 bedrooms, 70.3 m²',
      details: 'South-east corner, balcony over the courtyard',
      listPrice: 365500
    },
    {
      id: 4,
      image: 'design/special-offers/assets/offer-TR-609.png',
      alt: 'Terrace, floor 6 interior',
      location: 'Terrace, floor 6',
      specs: '2 bedrooms, 74.8 m²',
      details: 'Old town side, balcony facing the old town',
      listPrice: 411000
    }
  ];

  const homes = rawHomes.map((home) => {
    const calculatedOfferPrice = Math.round((home.listPrice * (1 - discount)) / 100) * 100;

    return {
    
      ...home,

      listPrice: formatPrice(home.listPrice),
      offerPrice: formatPrice(calculatedOfferPrice)
    };
  })
</script>

<section id="special-offers" class="special-offers">
  <div class="special-offers-container">
    <div class="special-offers-header">
      <h2 class="special-offers-title">Special offers</h2>
      <p class="special-offers-subtitle">
        Four homes at 7% off the list price<br>
        until 31 December.
      </p>
    </div>

    <div class="special-offers-grid">
      {#each homes as homes (homes.id)}
        <article class="homes-card">
          <div class="homes-image-wrapper">
            <img
              src={homes.image}
              alt={homes.alt}
            />
          </div>

          <div class="homes-info">
            <p class="homes-location">{homes.location}</p>
            <p class="homes-specs">{homes.specs}</p>
            <p class="homes-details">{homes.details}</p>

            <div class="homes-prices">
              <span class="homes-current-price">{homes.offerPrice}</span>
              <span class="homes-old-price">{homes.listPrice}</span>
            </div>

            <!-- Ссылка будет работать в файле основного проекта App.svelte -->
            <a class="homes-link" href="#visit" on:click|preventDefault={openCallback}>Book a viewing</a>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>


<style>
  .special-offers {
    margin-bottom: 32px;
  }

  .special-offers-container {
    margin: 0 32px;
  }

  .special-offers-header {
    display: flex;
    justify-content: space-between;
    margin: 0 5% 32px 0;
  }

  .special-offers-title {
    font-size: var(--step-head);
  }

  .special-offers-subtitle {
    font-size: var(--step-body);
  }

  .special-offers-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 326px));
    gap: 24px; 
  }

  .homes-card {
    display: flex;
    flex-direction: column;
  }

  .homes-image-wrapper {
    width: 100%;
    margin-bottom: 24px;
    aspect-ratio: 4 / 5;
  }

  .homes-image-wrapper img {
    width: 100%;
    height: 100%;
  }

   .homes-info {
    display: flex;
    flex-direction: column;
  } 

  .homes-location {
    font-size:  14px;
    color: #6b6763;
  }

  .homes-specs {
    font-size: 24px;
    color: #333231;
  }

  .homes-details {
    font-size: 14px;
    color: #6b6763;
  }

  .homes-prices {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin: 14px 0;
  }

  .homes-current-price {
    font-size: 24px;
    font-weight: 500;
    color: #333231;
  }

  .homes-old-price {
    font-size: 14px;
    color: #6b6763;
  }

  .homes-link {
    font-size: 17px;
    color: #333231;
    text-decoration: underline !important;
    text-underline-offset: 3px;
  }

  /* Планшеты */ 
  @media (max-width: 1024px){
    .special-offers-grid {
    grid-template-columns: repeat(2, minmax(0, 340px));
    gap: 48px 24px; 
  }
  }

  /* Телефоны */ 
  @media (max-width: 600px){
    
    .special-offers-grid {
    display: flex;
    justify-content: flex-start;
    gap: 12px; 
    overflow-x: auto; 
  }

  .homes-card {
    flex: 0 0 280px;
    scroll-snap-align: start;
  }
  
  }
</style>