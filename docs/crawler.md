# 🕷️ Data Crawler Implementation Plan

## Overview

The data crawler is an automated system that collects pet food information from various online sources daily. It ensures the database stays up-to-date with the latest product information, prices, and reviews.

## 🛠️ Tech Stack

- **Runtime**: Node.js with TypeScript
- **Web Scraping**: Puppeteer (Chrome automation)
- **HTTP Requests**: Axios for API calls
- **Data Processing**: Cheerio for HTML parsing
- **Scheduling**: node-cron for job scheduling
- **Queue Management**: Bull Queue with Redis
- **Data Validation**: Zod schemas
- **Database**: PostgreSQL with Drizzle ORM
- **Monitoring**: Winston logging

## 📁 Project Structure

```
crawler/
├── src/
│   ├── scrapers/             # Website-specific scrapers
│   │   ├── chewyScraper.ts
│   │   ├── petcoScraper.ts
│   │   ├── petsmartScraper.ts
│   │   ├── amazonScraper.ts
│   │   ├── manufacturerScrapers/
│   │   │   ├── royalCaninScraper.ts
│   │   │   ├── hillsScraper.ts
│   │   │   └── purinaScraper.ts
│   │   └── reviewScrapers/
│   │       ├── petFoodAdvisorScraper.ts
│   │       └── dogFoodAdvisorScraper.ts
│   ├── processors/           # Data processing logic
│   │   ├── productProcessor.ts
│   │   ├── ingredientProcessor.ts
│   │   ├── priceProcessor.ts
│   │   ├── reviewProcessor.ts
│   │   └── healthScoreProcessor.ts
│   ├── schedulers/           # Cron job handlers
│   │   ├── dailyCrawler.ts
│   │   ├── priceMonitor.ts
│   │   ├── reviewAggregator.ts
│   │   └── healthScoreUpdater.ts
│   ├── utils/                # Utility functions
│   │   ├── browserManager.ts
│   │   ├── dataValidator.ts
│   │   ├── rateLimiter.ts
│   │   ├── proxyManager.ts
│   │   └── logger.ts
│   ├── types/                # TypeScript types
│   │   ├── scraper.ts
│   │   ├── product.ts
│   │   └── crawler.ts
│   ├── config/               # Configuration files
│   │   ├── scrapers.json
│   │   ├── schedules.json
│   │   └── proxies.json
│   └── index.ts              # Application entry point
├── tests/                    # Test files
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── package.json
```

## 🎯 Target Data Sources

### 1. E-commerce Platforms

#### Chewy.com

- **Products**: 50,000+ pet food items
- **Data Points**: Name, brand, price, description, ingredients, reviews
- **Update Frequency**: Daily
- **API Available**: Limited (scraping required)

#### Petco.com

- **Products**: 30,000+ pet food items
- **Data Points**: Product details, pricing, availability, reviews
- **Update Frequency**: Daily
- **API Available**: No

#### Petsmart.com

- **Products**: 25,000+ pet food items
- **Data Points**: Product information, prices, store availability
- **Update Frequency**: Daily
- **API Available**: No

#### Amazon.com

- **Products**: 100,000+ pet food items
- **Data Points**: Prices, reviews, ratings, seller information
- **Update Frequency**: Every 6 hours
- **API Available**: Yes (Product Advertising API)

### 2. Manufacturer Websites

#### Royal Canin

- **Products**: 200+ specialized formulas
- **Data Points**: Detailed nutritional information, ingredient analysis
- **Update Frequency**: Weekly
- **API Available**: No

#### Hill's Science Diet

- **Products**: 150+ veterinary formulas
- **Data Points**: Clinical studies, nutritional profiles
- **Update Frequency**: Weekly
- **API Available**: No

#### Purina

- **Products**: 500+ products across multiple brands
- **Data Points**: Product specifications, feeding guides
- **Update Frequency**: Weekly
- **API Available**: Limited

### 3. Review & Information Sites

#### PetFoodAdvisor.com

- **Data Points**: Expert reviews, ingredient analysis, health ratings
- **Update Frequency**: Daily
- **API Available**: No

#### DogFoodAdvisor.com

- **Data Points**: Dog food reviews, recalls, ingredient database
- **Update Frequency**: Daily
- **API Available**: No

## 🕷️ Scraping Architecture

### Base Scraper Class

```typescript
abstract class BaseScraper {
  protected browser: Browser;
  protected page: Page;
  protected rateLimiter: RateLimiter;
  protected logger: Logger;

  constructor(config: ScraperConfig) {
    this.browser = config.browser;
    this.rateLimiter = new RateLimiter(config.rateLimit);
    this.logger = new Logger(config.name);
  }

  abstract async scrapeProducts(): Promise<Product[]>;
  abstract async scrapeProductDetails(
    productId: string
  ): Promise<ProductDetails>;
  abstract async scrapeReviews(productId: string): Promise<Review[]>;

  protected async navigateToPage(url: string): Promise<void> {
    await this.rateLimiter.wait();
    await this.page.goto(url, { waitUntil: "networkidle2" });
  }

  protected async extractText(selector: string): Promise<string> {
    const element = await this.page.$(selector);
    return element ? await element.textContent() : "";
  }

  protected async extractAttribute(
    selector: string,
    attribute: string
  ): Promise<string> {
    const element = await this.page.$(selector);
    return element ? (await element.getAttribute(attribute)) || "" : "";
  }
}
```

### Chewy Scraper Implementation

```typescript
class ChewyScraper extends BaseScraper {
  private readonly baseUrl = "https://www.chewy.com";
  private readonly searchUrl = "https://www.chewy.com/s?query=";

  async scrapeProducts(): Promise<Product[]> {
    const products: Product[] = [];
    const categories = ["dog-food", "cat-food", "dog-treats", "cat-treats"];

    for (const category of categories) {
      const categoryProducts = await this.scrapeCategory(category);
      products.push(...categoryProducts);
    }

    return products;
  }

  private async scrapeCategory(category: string): Promise<Product[]> {
    const products: Product[] = [];
    let page = 1;
    let hasMorePages = true;

    while (hasMorePages) {
      const url = `${this.baseUrl}/b/${category}_c${page}`;
      await this.navigateToPage(url);

      const productElements = await this.page.$$(
        '[data-testid="product-tile"]'
      );

      for (const element of productElements) {
        try {
          const product = await this.extractProductFromElement(element);
          if (product) {
            products.push(product);
          }
        } catch (error) {
          this.logger.error(`Error extracting product: ${error.message}`);
        }
      }

      // Check if there are more pages
      const nextButton = await this.page.$('[data-testid="pagination-next"]');
      hasMorePages = nextButton !== null;
      page++;
    }

    return products;
  }

  private async extractProductFromElement(
    element: ElementHandle
  ): Promise<Product | null> {
    try {
      const name = await element.$eval(
        '[data-testid="product-title"]',
        (el) => el.textContent
      );
      const price = await element.$eval(
        '[data-testid="product-price"]',
        (el) => el.textContent
      );
      const imageUrl = await element.$eval("img", (el) => el.src);
      const productUrl = await element.$eval("a", (el) => el.href);

      if (!name || !price) return null;

      return {
        name: name.trim(),
        price: this.parsePrice(price),
        imageUrl,
        productUrl,
        source: "chewy",
        scrapedAt: new Date(),
      };
    } catch (error) {
      this.logger.error(`Error extracting product data: ${error.message}`);
      return null;
    }
  }

  async scrapeProductDetails(productId: string): Promise<ProductDetails> {
    const url = `${this.baseUrl}/dp/${productId}`;
    await this.navigateToPage(url);

    const details: ProductDetails = {
      id: productId,
      name: await this.extractText('[data-testid="product-title"]'),
      description: await this.extractText(
        '[data-testid="product-description"]'
      ),
      ingredients: await this.extractIngredients(),
      nutritionalInfo: await this.extractNutritionalInfo(),
      reviews: await this.scrapeReviews(productId),
      images: await this.extractImages(),
      specifications: await this.extractSpecifications(),
    };

    return details;
  }

  private async extractIngredients(): Promise<string[]> {
    const ingredientsText = await this.extractText(
      '[data-testid="ingredients"]'
    );
    return ingredientsText
      .split(",")
      .map((ingredient) => ingredient.trim())
      .filter((ingredient) => ingredient.length > 0);
  }

  private async extractNutritionalInfo(): Promise<NutritionalInfo> {
    const nutritionTable = await this.page.$('[data-testid="nutrition-facts"]');
    if (!nutritionTable) return {};

    const nutritionData: NutritionalInfo = {};
    const rows = await nutritionTable.$$("tr");

    for (const row of rows) {
      const cells = await row.$$("td");
      if (cells.length >= 2) {
        const label = await cells[0].textContent();
        const value = await cells[1].textContent();

        if (label && value) {
          nutritionData[label.toLowerCase().replace(/\s+/g, "_")] =
            this.parseNutritionValue(value);
        }
      }
    }

    return nutritionData;
  }

  private parsePrice(priceText: string): number {
    const match = priceText.match(/\$(\d+\.?\d*)/);
    return match ? parseFloat(match[1]) : 0;
  }

  private parseNutritionValue(value: string): number {
    const match = value.match(/(\d+\.?\d*)/);
    return match ? parseFloat(match[1]) : 0;
  }
}
```

## 🔄 Data Processing Pipeline

### Product Processor

```typescript
class ProductProcessor {
  private validator: DataValidator;
  private healthScorer: HealthScoreProcessor;

  constructor() {
    this.validator = new DataValidator();
    this.healthScorer = new HealthScoreProcessor();
  }

  async processProduct(rawProduct: RawProduct): Promise<ProcessedProduct> {
    // Validate data
    const validatedProduct = await this.validator.validateProduct(rawProduct);

    // Standardize format
    const standardizedProduct = this.standardizeProduct(validatedProduct);

    // Calculate health score
    const healthScore = await this.healthScorer.calculateHealthScore(
      standardizedProduct
    );

    // Enrich with additional data
    const enrichedProduct = await this.enrichProduct(standardizedProduct);

    return {
      ...enrichedProduct,
      healthScore,
      processedAt: new Date(),
    };
  }

  private standardizeProduct(product: ValidatedProduct): StandardizedProduct {
    return {
      name: this.cleanProductName(product.name),
      brand: this.standardizeBrandName(product.brand),
      animalType: this.determineAnimalType(product.name, product.description),
      lifeStage: this.determineLifeStage(product.name, product.description),
      ingredients: this.standardizeIngredients(product.ingredients),
      nutritionalInfo: this.standardizeNutrition(product.nutritionalInfo),
      price: this.standardizePrice(product.price, product.currency),
      weight: this.standardizeWeight(product.weight, product.weightUnit),
    };
  }

  private cleanProductName(name: string): string {
    return name
      .replace(/\s+/g, " ")
      .replace(/[^\w\s-]/g, "")
      .trim();
  }

  private standardizeBrandName(brand: string): string {
    const brandMappings: Record<string, string> = {
      "royal canin": "Royal Canin",
      hills: "Hill's Science Diet",
      "purina pro plan": "Purina Pro Plan",
      "blue buffalo": "Blue Buffalo",
    };

    const lowerBrand = brand.toLowerCase();
    return brandMappings[lowerBrand] || brand;
  }

  private determineAnimalType(
    name: string,
    description: string
  ): "cat" | "dog" {
    const text = `${name} ${description}`.toLowerCase();

    if (text.includes("cat") || text.includes("feline")) {
      return "cat";
    } else if (text.includes("dog") || text.includes("canine")) {
      return "dog";
    }

    // Default to dog if unclear
    return "dog";
  }

  private determineLifeStage(name: string, description: string): string {
    const text = `${name} ${description}`.toLowerCase();

    if (text.includes("puppy") || text.includes("kitten")) {
      return "puppy";
    } else if (text.includes("senior") || text.includes("mature")) {
      return "senior";
    } else if (text.includes("adult")) {
      return "adult";
    }

    return "all";
  }

  private standardizeIngredients(
    ingredients: string[]
  ): StandardizedIngredient[] {
    return ingredients.map((ingredient, index) => ({
      name: this.cleanIngredientName(ingredient),
      order: index + 1,
      isPrimary: index < 5, // First 5 ingredients are considered primary
      category: this.categorizeIngredient(ingredient),
    }));
  }

  private cleanIngredientName(ingredient: string): string {
    return ingredient
      .replace(/\s+/g, " ")
      .replace(/[^\w\s-]/g, "")
      .trim();
  }

  private categorizeIngredient(ingredient: string): string {
    const lowerIngredient = ingredient.toLowerCase();

    if (
      lowerIngredient.includes("chicken") ||
      lowerIngredient.includes("beef") ||
      lowerIngredient.includes("fish") ||
      lowerIngredient.includes("lamb")
    ) {
      return "protein";
    } else if (
      lowerIngredient.includes("rice") ||
      lowerIngredient.includes("corn") ||
      lowerIngredient.includes("wheat") ||
      lowerIngredient.includes("oats")
    ) {
      return "carbohydrate";
    } else if (
      lowerIngredient.includes("oil") ||
      lowerIngredient.includes("fat")
    ) {
      return "fat";
    } else if (
      lowerIngredient.includes("vitamin") ||
      lowerIngredient.includes("mineral")
    ) {
      return "vitamin_mineral";
    }

    return "other";
  }
}
```

### Health Score Processor

```typescript
class HealthScoreProcessor {
  private ingredientDatabase: IngredientDatabase;
  private nutritionAnalyzer: NutritionAnalyzer;

  constructor() {
    this.ingredientDatabase = new IngredientDatabase();
    this.nutritionAnalyzer = new NutritionAnalyzer();
  }

  async calculateHealthScore(
    product: StandardizedProduct
  ): Promise<HealthScore> {
    const ingredientScore = await this.analyzeIngredients(product.ingredients);
    const nutritionScore = this.analyzeNutrition(product.nutritionalInfo);
    const processingScore = this.analyzeProcessing(product.ingredients);
    const allergenScore = this.analyzeAllergenRisk(product.ingredients);

    const overallScore = this.calculateOverallScore({
      ingredientScore,
      nutritionScore,
      processingScore,
      allergenScore,
    });

    return {
      overall: overallScore,
      breakdown: {
        ingredients: ingredientScore,
        nutrition: nutritionScore,
        processing: processingScore,
        allergens: allergenScore,
      },
      calculatedAt: new Date(),
    };
  }

  private async analyzeIngredients(
    ingredients: StandardizedIngredient[]
  ): Promise<number> {
    let totalScore = 0;
    let ingredientCount = 0;

    for (const ingredient of ingredients) {
      const ingredientData = await this.ingredientDatabase.getIngredient(
        ingredient.name
      );

      if (ingredientData) {
        const score = this.calculateIngredientScore(
          ingredientData,
          ingredient.order
        );
        totalScore += score;
        ingredientCount++;
      }
    }

    return ingredientCount > 0 ? totalScore / ingredientCount : 5;
  }

  private calculateIngredientScore(
    ingredient: IngredientData,
    order: number
  ): number {
    let score = ingredient.baseScore;

    // Boost score for primary ingredients (first 5)
    if (order <= 5) {
      score += 1;
    }

    // Penalize for artificial additives
    if (ingredient.isArtificial) {
      score -= 2;
    }

    // Boost for organic ingredients
    if (ingredient.isOrganic) {
      score += 1.5;
    }

    return Math.max(1, Math.min(10, score));
  }

  private analyzeNutrition(nutrition: NutritionalInfo): number {
    return this.nutritionAnalyzer.analyzeNutritionalBalance(nutrition);
  }

  private analyzeProcessing(ingredients: StandardizedIngredient[]): number {
    let score = 8; // Start with good score

    // Check for highly processed ingredients
    const processedIngredients = ingredients.filter((ingredient) =>
      this.isHighlyProcessed(ingredient.name)
    );

    // Reduce score based on processing level
    score -= processedIngredients.length * 0.5;

    return Math.max(1, Math.min(10, score));
  }

  private analyzeAllergenRisk(ingredients: StandardizedIngredient[]): number {
    let riskScore = 1; // Start with low risk

    const commonAllergens = [
      "chicken",
      "beef",
      "dairy",
      "wheat",
      "corn",
      "soy",
      "eggs",
    ];

    for (const ingredient of ingredients) {
      const lowerName = ingredient.name.toLowerCase();

      if (commonAllergens.some((allergen) => lowerName.includes(allergen))) {
        riskScore += 0.5;
      }
    }

    return Math.max(1, Math.min(10, riskScore));
  }

  private calculateOverallScore(scores: {
    ingredientScore: number;
    nutritionScore: number;
    processingScore: number;
    allergenScore: number;
  }): number {
    const weights = {
      ingredientScore: 0.4,
      nutritionScore: 0.3,
      processingScore: 0.2,
      allergenScore: 0.1,
    };

    const weightedScore =
      scores.ingredientScore * weights.ingredientScore +
      scores.nutritionScore * weights.nutritionScore +
      scores.processingScore * weights.processingScore +
      (10 - scores.allergenScore) * weights.allergenScore; // Invert allergen score

    return Math.round(weightedScore * 10) / 10;
  }

  private isHighlyProcessed(ingredientName: string): boolean {
    const processedKeywords = [
      "meal",
      "by-product",
      "artificial",
      "preservative",
      "dye",
      "flavor",
    ];

    const lowerName = ingredientName.toLowerCase();
    return processedKeywords.some((keyword) => lowerName.includes(keyword));
  }
}
```

## ⏰ Scheduling System

### Daily Crawler Scheduler

```typescript
class DailyCrawlerScheduler {
  private cron: CronJob;
  private queue: Queue;
  private scrapers: BaseScraper[];

  constructor() {
    this.queue = new Queue("daily-crawler", {
      redis: {
        host: process.env.REDIS_HOST,
        port: parseInt(process.env.REDIS_PORT!),
      },
    });

    this.initializeScrapers();
    this.setupCronJob();
  }

  private initializeScrapers(): void {
    this.scrapers = [
      new ChewyScraper(),
      new PetcoScraper(),
      new PetsmartScraper(),
      new AmazonScraper(),
    ];
  }

  private setupCronJob(): void {
    // Run daily at 2 AM
    this.cron = new CronJob(
      "0 2 * * *",
      async () => {
        await this.executeDailyCrawl();
      },
      null,
      true,
      "America/New_York"
    );
  }

  private async executeDailyCrawl(): Promise<void> {
    const logger = new Logger("DailyCrawler");
    logger.info("Starting daily crawl process");

    try {
      // Process each scraper
      for (const scraper of this.scrapers) {
        await this.processScraper(scraper);
      }

      // Update health scores for all products
      await this.updateHealthScores();

      // Clean up old data
      await this.cleanupOldData();

      logger.info("Daily crawl process completed successfully");
    } catch (error) {
      logger.error(`Daily crawl process failed: ${error.message}`);
      throw error;
    }
  }

  private async processScraper(scraper: BaseScraper): Promise<void> {
    const logger = new Logger(`Scraper-${scraper.constructor.name}`);

    try {
      logger.info(`Starting scraper: ${scraper.constructor.name}`);

      // Add scraping job to queue
      await this.queue.add("scrape-products", {
        scraper: scraper.constructor.name,
        timestamp: new Date(),
      });

      logger.info(`Scraper ${scraper.constructor.name} queued successfully`);
    } catch (error) {
      logger.error(
        `Failed to queue scraper ${scraper.constructor.name}: ${error.message}`
      );
    }
  }

  private async updateHealthScores(): Promise<void> {
    const logger = new Logger("HealthScoreUpdater");

    try {
      // Get all products that need health score updates
      const products = await this.getProductsForHealthUpdate();

      for (const product of products) {
        await this.queue.add("update-health-score", {
          productId: product.id,
          timestamp: new Date(),
        });
      }

      logger.info(
        `Queued ${products.length} products for health score updates`
      );
    } catch (error) {
      logger.error(`Failed to queue health score updates: ${error.message}`);
    }
  }

  private async cleanupOldData(): Promise<void> {
    const logger = new Logger("DataCleanup");

    try {
      // Remove products that haven't been updated in 30 days
      const cutoffDate = new Date();
      cutoffDate.setDate(cutoffDate.getDate() - 30);

      await this.removeStaleProducts(cutoffDate);

      // Clean up old crawl logs
      await this.cleanupCrawlLogs(cutoffDate);

      logger.info("Data cleanup completed successfully");
    } catch (error) {
      logger.error(`Data cleanup failed: ${error.message}`);
    }
  }
}
```

### Queue Processing

```typescript
class CrawlerQueueProcessor {
  private queue: Queue;
  private processor: ProductProcessor;

  constructor() {
    this.queue = new Queue("daily-crawler", {
      redis: {
        host: process.env.REDIS_HOST,
        port: parseInt(process.env.REDIS_PORT!),
      },
    });

    this.processor = new ProductProcessor();
    this.setupQueueProcessors();
  }

  private setupQueueProcessors(): void {
    // Process scraping jobs
    this.queue.process("scrape-products", 5, async (job) => {
      const { scraper } = job.data;
      await this.processScrapingJob(scraper);
    });

    // Process health score updates
    this.queue.process("update-health-score", 10, async (job) => {
      const { productId } = job.data;
      await this.processHealthScoreUpdate(productId);
    });

    // Process review aggregation
    this.queue.process("aggregate-reviews", 3, async (job) => {
      const { productId } = job.data;
      await this.processReviewAggregation(productId);
    });
  }

  private async processScrapingJob(scraperName: string): Promise<void> {
    const logger = new Logger(`QueueProcessor-${scraperName}`);

    try {
      const scraper = this.getScraperByName(scraperName);
      const products = await scraper.scrapeProducts();

      for (const product of products) {
        const processedProduct = await this.processor.processProduct(product);
        await this.saveProduct(processedProduct);
      }

      logger.info(`Processed ${products.length} products from ${scraperName}`);
    } catch (error) {
      logger.error(
        `Failed to process scraping job for ${scraperName}: ${error.message}`
      );
      throw error;
    }
  }

  private async processHealthScoreUpdate(productId: string): Promise<void> {
    const logger = new Logger("HealthScoreProcessor");

    try {
      const product = await this.getProduct(productId);
      if (!product) {
        logger.warn(`Product ${productId} not found for health score update`);
        return;
      }

      const healthScore = await this.processor.calculateHealthScore(product);
      await this.updateProductHealthScore(productId, healthScore);

      logger.info(
        `Updated health score for product ${productId}: ${healthScore.overall}`
      );
    } catch (error) {
      logger.error(
        `Failed to update health score for product ${productId}: ${error.message}`
      );
      throw error;
    }
  }

  private async processReviewAggregation(productId: string): Promise<void> {
    const logger = new Logger("ReviewAggregator");

    try {
      const product = await this.getProduct(productId);
      if (!product) {
        logger.warn(`Product ${productId} not found for review aggregation`);
        return;
      }

      // Aggregate reviews from multiple sources
      const reviews = await this.aggregateReviews(product);
      await this.saveReviews(productId, reviews);

      logger.info(
        `Aggregated ${reviews.length} reviews for product ${productId}`
      );
    } catch (error) {
      logger.error(
        `Failed to aggregate reviews for product ${productId}: ${error.message}`
      );
      throw error;
    }
  }
}
```

## 🛡️ Error Handling & Resilience

### Retry Mechanism

```typescript
class RetryManager {
  private maxRetries: number;
  private baseDelay: number;

  constructor(maxRetries: number = 3, baseDelay: number = 1000) {
    this.maxRetries = maxRetries;
    this.baseDelay = baseDelay;
  }

  async executeWithRetry<T>(
    operation: () => Promise<T>,
    context: string
  ): Promise<T> {
    let lastError: Error;

    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error as Error;

        if (attempt === this.maxRetries) {
          throw new Error(
            `Failed after ${this.maxRetries} attempts: ${lastError.message}`
          );
        }

        const delay = this.calculateDelay(attempt);
        await this.sleep(delay);

        console.log(
          `Retry ${attempt}/${this.maxRetries} for ${context} after ${delay}ms`
        );
      }
    }

    throw lastError!;
  }

  private calculateDelay(attempt: number): number {
    // Exponential backoff with jitter
    const exponentialDelay = this.baseDelay * Math.pow(2, attempt - 1);
    const jitter = Math.random() * 0.1 * exponentialDelay;
    return exponentialDelay + jitter;
  }

  private sleep(ms: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, ms));
  }
}
```

### Rate Limiting

```typescript
class RateLimiter {
  private requests: Map<string, number[]> = new Map();
  private maxRequests: number;
  private windowMs: number;

  constructor(maxRequests: number = 10, windowMs: number = 60000) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
  }

  async wait(identifier: string = "default"): Promise<void> {
    const now = Date.now();
    const requests = this.requests.get(identifier) || [];

    // Remove old requests outside the window
    const validRequests = requests.filter((time) => now - time < this.windowMs);

    if (validRequests.length >= this.maxRequests) {
      const oldestRequest = Math.min(...validRequests);
      const waitTime = this.windowMs - (now - oldestRequest);

      if (waitTime > 0) {
        await this.sleep(waitTime);
      }
    }

    // Add current request
    validRequests.push(now);
    this.requests.set(identifier, validRequests);
  }

  private sleep(ms: number): Promise<void> {
    return new Promise((resolve) => setTimeout(resolve, ms));
  }
}
```

## 📊 Monitoring & Analytics

### Crawler Metrics

```typescript
class CrawlerMetrics {
  private metrics: Map<string, number> = new Map();
  private logger: Logger;

  constructor() {
    this.logger = new Logger("CrawlerMetrics");
  }

  incrementCounter(metric: string, value: number = 1): void {
    const current = this.metrics.get(metric) || 0;
    this.metrics.set(metric, current + value);
  }

  setGauge(metric: string, value: number): void {
    this.metrics.set(metric, value);
  }

  recordTiming(metric: string, duration: number): void {
    this.metrics.set(`${metric}_duration`, duration);
    this.incrementCounter(`${metric}_count`);
  }

  getMetrics(): Record<string, number> {
    return Object.fromEntries(this.metrics);
  }

  async reportMetrics(): Promise<void> {
    const metrics = this.getMetrics();

    // Log metrics
    this.logger.info("Crawler Metrics:", metrics);

    // Send to monitoring service
    await this.sendToMonitoring(metrics);
  }

  private async sendToMonitoring(
    metrics: Record<string, number>
  ): Promise<void> {
    // Implementation for sending metrics to monitoring service
    // e.g., DataDog, New Relic, or custom dashboard
  }
}
```

## 🧪 Testing Strategy

### Unit Tests

```typescript
describe("ProductProcessor", () => {
  let processor: ProductProcessor;
  let mockValidator: jest.Mocked<DataValidator>;
  let mockHealthScorer: jest.Mocked<HealthScoreProcessor>;

  beforeEach(() => {
    mockValidator = {
      validateProduct: jest.fn(),
    } as any;

    mockHealthScorer = {
      calculateHealthScore: jest.fn(),
    } as any;

    processor = new ProductProcessor();
    processor["validator"] = mockValidator;
    processor["healthScorer"] = mockHealthScorer;
  });

  it("should process product correctly", async () => {
    const rawProduct: RawProduct = {
      name: "Test Dog Food",
      brand: "Test Brand",
      ingredients: ["chicken", "rice", "carrots"],
      price: "$29.99",
    };

    const validatedProduct: ValidatedProduct = {
      ...rawProduct,
      validated: true,
    };

    const healthScore: HealthScore = {
      overall: 8.5,
      breakdown: {
        ingredients: 8,
        nutrition: 9,
        processing: 8,
        allergens: 7,
      },
      calculatedAt: new Date(),
    };

    mockValidator.validateProduct.mockResolvedValue(validatedProduct);
    mockHealthScorer.calculateHealthScore.mockResolvedValue(healthScore);

    const result = await processor.processProduct(rawProduct);

    expect(result.name).toBe("Test Dog Food");
    expect(result.healthScore.overall).toBe(8.5);
    expect(mockValidator.validateProduct).toHaveBeenCalledWith(rawProduct);
    expect(mockHealthScorer.calculateHealthScore).toHaveBeenCalled();
  });
});
```

### Integration Tests

```typescript
describe("ChewyScraper Integration", () => {
  let scraper: ChewyScraper;
  let browser: Browser;

  beforeAll(async () => {
    browser = await puppeteer.launch({ headless: true });
  });

  afterAll(async () => {
    await browser.close();
  });

  beforeEach(() => {
    scraper = new ChewyScraper({ browser });
  });

  it("should scrape product details", async () => {
    const productId = "test-product-id";

    // Mock the page content
    const mockPage = {
      goto: jest.fn(),
      $: jest.fn(),
      $$: jest.fn(),
      $eval: jest.fn(),
    };

    scraper["page"] = mockPage as any;

    // Mock product details
    mockPage.$eval.mockImplementation((selector, callback) => {
      if (selector === '[data-testid="product-title"]') {
        return Promise.resolve("Test Product");
      }
      if (selector === '[data-testid="product-description"]') {
        return Promise.resolve("Test Description");
      }
      return Promise.resolve("");
    });

    const result = await scraper.scrapeProductDetails(productId);

    expect(result.name).toBe("Test Product");
    expect(result.description).toBe("Test Description");
  });
});
```

## 🚀 Deployment

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:18-alpine

# Install Chrome dependencies
RUN apk add --no-cache \
    chromium \
    nss \
    freetype \
    freetype-dev \
    harfbuzz \
    ca-certificates \
    ttf-freefont

# Set Chrome path
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S crawler -u 1001
USER crawler

CMD ["npm", "start"]
```

### Environment Configuration

```bash
# .env
DATABASE_URL=postgresql://user:password@localhost:5432/petfood_db
REDIS_URL=redis://localhost:6379
NODE_ENV=production
LOG_LEVEL=info
MAX_CONCURRENT_SCRAPERS=5
RATE_LIMIT_REQUESTS=10
RATE_LIMIT_WINDOW_MS=60000
```

### Kubernetes Deployment

```yaml
# k8s-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pet-food-crawler
spec:
  replicas: 2
  selector:
    matchLabels:
      app: pet-food-crawler
  template:
    metadata:
      labels:
        app: pet-food-crawler
    spec:
      containers:
        - name: crawler
          image: pet-food-crawler:latest
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: url
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: redis-secret
                  key: url
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "500m"
```

## 📈 Performance Metrics

### Key Performance Indicators

- **Crawl Success Rate**: > 95%
- **Data Quality Score**: > 90%
- **Processing Time**: < 5 minutes per 1000 products
- **Error Rate**: < 2%
- **Uptime**: > 99.5%

### Monitoring Dashboard

```typescript
interface CrawlerDashboard {
  totalProducts: number;
  productsScrapedToday: number;
  averageHealthScore: number;
  topBrands: Array<{ name: string; count: number }>;
  crawlStatus: "running" | "completed" | "failed";
  lastCrawlTime: Date;
  nextCrawlTime: Date;
  errorCount: number;
  successRate: number;
}
```

---

_This data crawler implementation plan provides a robust, scalable system for automatically collecting and processing pet food information from multiple sources while maintaining data quality and system reliability._
