# ⚙️ Backend Implementation Plan

## Overview

The backend is a Hono-based API server that provides data management, business logic, and API endpoints for the pet food information website. It uses PostgreSQL with Drizzle ORM for data persistence.

## 🛠️ Tech Stack

- **Framework**: Hono (lightweight web framework)
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM
- **Validation**: Zod
- **Authentication**: JWT with bcrypt
- **Rate Limiting**: Redis
- **Caching**: Redis
- **Documentation**: OpenAPI/Swagger
- **Testing**: Vitest
- **Deployment**: Railway/Render

## 📁 Project Structure

```
backend/
├── src/
│   ├── routes/               # API route handlers
│   │   ├── products.ts
│   │   ├── ingredients.ts
│   │   ├── brands.ts
│   │   ├── reviews.ts
│   │   ├── search.ts
│   │   └── health.ts
│   ├── services/             # Business logic
│   │   ├── productService.ts
│   │   ├── ingredientService.ts
│   │   ├── healthAnalysisService.ts
│   │   ├── searchService.ts
│   │   └── reviewService.ts
│   ├── models/               # Database models
│   │   ├── product.ts
│   │   ├── ingredient.ts
│   │   ├── brand.ts
│   │   ├── review.ts
│   │   └── health.ts
│   ├── utils/                # Utility functions
│   │   ├── database.ts
│   │   ├── validation.ts
│   │   ├── healthScoring.ts
│   │   └── searchUtils.ts
│   ├── types/                # TypeScript types
│   │   ├── api.ts
│   │   ├── database.ts
│   │   └── common.ts
│   ├── middleware/           # Custom middleware
│   │   ├── auth.ts
│   │   ├── rateLimit.ts
│   │   ├── cors.ts
│   │   └── logging.ts
│   └── index.ts              # Application entry point
├── drizzle/                  # Database migrations
│   ├── migrations/
│   └── schema.ts
├── tests/                    # Test files
│   ├── unit/
│   ├── integration/
│   └── fixtures/
└── package.json
```

## 🗄️ Database Schema

### Core Tables

```sql
-- Products table
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  brand_id UUID REFERENCES brands(id),
  animal_type VARCHAR(10) CHECK (animal_type IN ('cat', 'dog')),
  life_stage VARCHAR(20) CHECK (life_stage IN ('puppy', 'adult', 'senior', 'all')),
  product_type VARCHAR(50), -- dry, wet, treats, etc.
  description TEXT,
  image_url VARCHAR(500),
  price DECIMAL(10,2),
  currency VARCHAR(3) DEFAULT 'USD',
  weight_grams INTEGER,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Brands table
CREATE TABLE brands (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL UNIQUE,
  description TEXT,
  website_url VARCHAR(500),
  logo_url VARCHAR(500),
  country VARCHAR(100),
  founded_year INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Ingredients table
CREATE TABLE ingredients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL UNIQUE,
  category VARCHAR(50), -- protein, carbohydrate, fat, vitamin, mineral
  description TEXT,
  health_rating INTEGER CHECK (health_rating BETWEEN 1 AND 10),
  allergen_risk BOOLEAN DEFAULT FALSE,
  common_allergens TEXT[], -- array of common allergens
  nutritional_value JSONB, -- detailed nutritional information
  created_at TIMESTAMP DEFAULT NOW()
);

-- Product ingredients junction table
CREATE TABLE product_ingredients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  ingredient_id UUID REFERENCES ingredients(id) ON DELETE CASCADE,
  percentage DECIMAL(5,2),
  is_primary BOOLEAN DEFAULT FALSE,
  order_index INTEGER,
  UNIQUE(product_id, ingredient_id)
);

-- Nutritional information table
CREATE TABLE nutritional_info (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  calories_per_100g DECIMAL(8,2),
  protein_percentage DECIMAL(5,2),
  fat_percentage DECIMAL(5,2),
  fiber_percentage DECIMAL(5,2),
  moisture_percentage DECIMAL(5,2),
  ash_percentage DECIMAL(5,2),
  carbohydrate_percentage DECIMAL(5,2),
  calcium_percentage DECIMAL(5,2),
  phosphorus_percentage DECIMAL(5,2),
  omega_3_percentage DECIMAL(5,2),
  omega_6_percentage DECIMAL(5,2),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Origins table
CREATE TABLE origins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  country VARCHAR(100) NOT NULL,
  region VARCHAR(100),
  certification_status VARCHAR(50),
  organic_certified BOOLEAN DEFAULT FALSE,
  sustainable_practices BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Product origins junction table
CREATE TABLE product_origins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  origin_id UUID REFERENCES origins(id) ON DELETE CASCADE,
  ingredient_type VARCHAR(50), -- main_ingredient, protein_source, etc.
  UNIQUE(product_id, origin_id, ingredient_type)
);

-- Reviews table
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  user_id UUID, -- nullable for anonymous reviews
  rating INTEGER CHECK (rating BETWEEN 1 AND 5),
  title VARCHAR(255),
  comment TEXT,
  source VARCHAR(50), -- user, expert, crawler
  verified_purchase BOOLEAN DEFAULT FALSE,
  helpful_votes INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Health metrics table
CREATE TABLE health_metrics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  overall_score DECIMAL(3,1) CHECK (overall_score BETWEEN 1.0 AND 10.0),
  ingredient_quality_score DECIMAL(3,1),
  nutritional_balance_score DECIMAL(3,1),
  digestibility_score DECIMAL(3,1),
  allergen_risk_score DECIMAL(3,1),
  processing_score DECIMAL(3,1),
  sustainability_score DECIMAL(3,1),
  last_calculated TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_products_brand ON products(brand_id);
CREATE INDEX idx_products_animal_type ON products(animal_type);
CREATE INDEX idx_products_life_stage ON products(life_stage);
CREATE INDEX idx_product_ingredients_product ON product_ingredients(product_id);
CREATE INDEX idx_product_ingredients_ingredient ON product_ingredients(ingredient_id);
CREATE INDEX idx_reviews_product ON reviews(product_id);
CREATE INDEX idx_health_metrics_product ON health_metrics(product_id);
```

## 🛣️ API Endpoints

### Products API

```typescript
// GET /api/products
interface GetProductsQuery {
  page?: number;
  limit?: number;
  animal_type?: "cat" | "dog";
  life_stage?: "puppy" | "adult" | "senior" | "all";
  brand_id?: string;
  min_health_score?: number;
  max_health_score?: number;
  min_price?: number;
  max_price?: number;
  sort_by?: "name" | "health_score" | "price" | "rating";
  sort_order?: "asc" | "desc";
}

// GET /api/products/:id
interface GetProductResponse {
  id: string;
  name: string;
  brand: Brand;
  animal_type: string;
  life_stage: string;
  description: string;
  ingredients: ProductIngredient[];
  nutritional_info: NutritionalInfo;
  health_metrics: HealthMetrics;
  origins: ProductOrigin[];
  reviews: Review[];
  similar_products: Product[];
}

// POST /api/products (Admin only)
interface CreateProductRequest {
  name: string;
  brand_id: string;
  animal_type: "cat" | "dog";
  life_stage: string;
  description: string;
  ingredients: Array<{
    ingredient_id: string;
    percentage: number;
    is_primary: boolean;
  }>;
  nutritional_info: NutritionalInfo;
}
```

### Ingredients API

```typescript
// GET /api/ingredients
interface GetIngredientsQuery {
  page?: number;
  limit?: number;
  category?: string;
  search?: string;
  health_rating_min?: number;
  health_rating_max?: number;
}

// GET /api/ingredients/:id
interface GetIngredientResponse {
  id: string;
  name: string;
  category: string;
  description: string;
  health_rating: number;
  allergen_risk: boolean;
  common_allergens: string[];
  nutritional_value: object;
  products_using: Array<{
    product_id: string;
    product_name: string;
    percentage: number;
  }>;
}
```

### Search API

```typescript
// GET /api/search
interface SearchQuery {
  q: string;
  type?: "products" | "ingredients" | "brands" | "all";
  filters?: SearchFilters;
  page?: number;
  limit?: number;
}

interface SearchResponse {
  results: SearchResult[];
  total: number;
  page: number;
  limit: number;
  facets: SearchFacets;
}

interface SearchResult {
  type: "product" | "ingredient" | "brand";
  id: string;
  name: string;
  description: string;
  relevance_score: number;
  highlights: string[];
}
```

### Health Analysis API

```typescript
// GET /api/health-analysis/:productId
interface HealthAnalysisResponse {
  product_id: string;
  overall_score: number;
  breakdown: {
    ingredient_quality: number;
    nutritional_balance: number;
    digestibility: number;
    allergen_risk: number;
    processing: number;
    sustainability: number;
  };
  recommendations: string[];
  concerns: string[];
  strengths: string[];
}
```

## 🔧 Core Services

### ProductService

```typescript
class ProductService {
  async getProducts(
    query: GetProductsQuery
  ): Promise<PaginatedResponse<Product>>;
  async getProductById(id: string): Promise<Product | null>;
  async createProduct(data: CreateProductRequest): Promise<Product>;
  async updateProduct(id: string, data: UpdateProductRequest): Promise<Product>;
  async deleteProduct(id: string): Promise<void>;
  async getSimilarProducts(
    productId: string,
    limit: number
  ): Promise<Product[]>;
  async getProductsByBrand(brandId: string): Promise<Product[]>;
}
```

### HealthAnalysisService

```typescript
class HealthAnalysisService {
  async calculateHealthScore(productId: string): Promise<HealthMetrics>;
  async analyzeIngredients(
    ingredients: ProductIngredient[]
  ): Promise<IngredientAnalysis>;
  async assessNutritionalBalance(
    nutrition: NutritionalInfo
  ): Promise<NutritionalAssessment>;
  async evaluateDigestibility(
    ingredients: ProductIngredient[]
  ): Promise<DigestibilityScore>;
  async checkAllergenRisk(
    ingredients: ProductIngredient[]
  ): Promise<AllergenRisk>;
  async assessProcessing(
    ingredients: ProductIngredient[]
  ): Promise<ProcessingScore>;
}
```

### SearchService

```typescript
class SearchService {
  async searchProducts(
    query: string,
    filters: SearchFilters
  ): Promise<SearchResult[]>;
  async searchIngredients(query: string): Promise<Ingredient[]>;
  async searchBrands(query: string): Promise<Brand[]>;
  async getSearchSuggestions(query: string): Promise<string[]>;
  async getSearchFacets(filters: SearchFilters): Promise<SearchFacets>;
}
```

## 🧮 Health Scoring Algorithm

### Scoring Components

1. **Ingredient Quality (25%)**

   - Natural vs. artificial ingredients
   - Organic certification
   - Processing methods
   - Additive content

2. **Nutritional Balance (25%)**

   - Protein content and quality
   - Fat content and omega ratios
   - Carbohydrate sources
   - Vitamin and mineral adequacy

3. **Digestibility (20%)**

   - Ingredient digestibility ratings
   - Fiber content
   - Processing impact on digestibility

4. **Allergen Risk (15%)**

   - Common allergen presence
   - Cross-contamination risk
   - Alternative protein sources

5. **Processing (10%)**

   - Heat processing impact
   - Preservative methods
   - Additive safety

6. **Sustainability (5%)**
   - Sourcing practices
   - Environmental impact
   - Ethical considerations

### Scoring Formula

```typescript
function calculateHealthScore(metrics: HealthMetrics): number {
  const weights = {
    ingredient_quality: 0.25,
    nutritional_balance: 0.25,
    digestibility: 0.2,
    allergen_risk: 0.15,
    processing: 0.1,
    sustainability: 0.05,
  };

  const weightedScore =
    metrics.ingredient_quality_score * weights.ingredient_quality +
    metrics.nutritional_balance_score * weights.nutritional_balance +
    metrics.digestibility_score * weights.digestibility +
    (10 - metrics.allergen_risk_score) * weights.allergen_risk + // Invert allergen risk
    metrics.processing_score * weights.processing +
    metrics.sustainability_score * weights.sustainability;

  return Math.round(weightedScore * 10) / 10; // Round to 1 decimal place
}
```

## 🔐 Authentication & Authorization

### JWT Implementation

```typescript
interface JWTPayload {
  user_id: string;
  email: string;
  role: "user" | "admin" | "moderator";
  iat: number;
  exp: number;
}

// Middleware for protected routes
const authMiddleware = async (c: Context, next: Next) => {
  const token = c.req.header("Authorization")?.replace("Bearer ", "");

  if (!token) {
    return c.json({ error: "No token provided" }, 401);
  }

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET!) as JWTPayload;
    c.set("user", payload);
    await next();
  } catch (error) {
    return c.json({ error: "Invalid token" }, 401);
  }
};
```

### Role-Based Access Control

```typescript
const requireRole = (roles: string[]) => {
  return async (c: Context, next: Next) => {
    const user = c.get("user") as JWTPayload;

    if (!roles.includes(user.role)) {
      return c.json({ error: "Insufficient permissions" }, 403);
    }

    await next();
  };
};

// Usage
app.get(
  "/api/admin/products",
  authMiddleware,
  requireRole(["admin"]),
  getProducts
);
```

## 🚀 Performance Optimization

### Database Optimization

```typescript
// Connection pooling
const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT!),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 20, // Maximum number of clients in the pool
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});

// Query optimization with indexes
const getProductsWithFilters = async (filters: ProductFilters) => {
  const query = db
    .select()
    .from(products)
    .leftJoin(brands, eq(products.brandId, brands.id))
    .leftJoin(healthMetrics, eq(products.id, healthMetrics.productId))
    .where(
      and(
        filters.animalType
          ? eq(products.animalType, filters.animalType)
          : undefined,
        filters.brandId ? eq(products.brandId, filters.brandId) : undefined,
        filters.minHealthScore
          ? gte(healthMetrics.overallScore, filters.minHealthScore)
          : undefined
      )
    )
    .limit(filters.limit || 20)
    .offset((filters.page || 0) * (filters.limit || 20));

  return query;
};
```

### Caching Strategy

```typescript
// Redis caching
const cache = new Redis(process.env.REDIS_URL!);

const getCachedProduct = async (productId: string) => {
  const cached = await cache.get(`product:${productId}`);
  if (cached) {
    return JSON.parse(cached);
  }

  const product = await productService.getProductById(productId);
  if (product) {
    await cache.setex(`product:${productId}`, 3600, JSON.stringify(product)); // 1 hour cache
  }

  return product;
};
```

### Rate Limiting

```typescript
const rateLimit = new Map<string, { count: number; resetTime: number }>();

const rateLimitMiddleware = (maxRequests: number, windowMs: number) => {
  return async (c: Context, next: Next) => {
    const ip =
      c.req.header("x-forwarded-for") || c.req.header("x-real-ip") || "unknown";
    const now = Date.now();
    const windowStart = now - windowMs;

    // Clean up old entries
    for (const [key, value] of rateLimit.entries()) {
      if (value.resetTime < windowStart) {
        rateLimit.delete(key);
      }
    }

    const userLimit = rateLimit.get(ip);

    if (!userLimit) {
      rateLimit.set(ip, { count: 1, resetTime: now });
    } else if (userLimit.resetTime < windowStart) {
      rateLimit.set(ip, { count: 1, resetTime: now });
    } else if (userLimit.count >= maxRequests) {
      return c.json({ error: "Rate limit exceeded" }, 429);
    } else {
      userLimit.count++;
    }

    await next();
  };
};
```

## 🧪 Testing Strategy

### Unit Tests

```typescript
// Example test for ProductService
describe("ProductService", () => {
  let productService: ProductService;
  let mockDb: any;

  beforeEach(() => {
    mockDb = {
      select: vi.fn().mockReturnThis(),
      from: vi.fn().mockReturnThis(),
      where: vi.fn().mockReturnThis(),
      limit: vi.fn().mockReturnThis(),
      offset: vi.fn().mockReturnThis(),
    };
    productService = new ProductService(mockDb);
  });

  it("should get products with filters", async () => {
    const mockProducts = [
      { id: "1", name: "Test Product", animal_type: "dog" },
    ];
    mockDb.execute = vi.fn().mockResolvedValue(mockProducts);

    const result = await productService.getProducts({
      animal_type: "dog",
      page: 0,
      limit: 10,
    });

    expect(result).toEqual(mockProducts);
    expect(mockDb.where).toHaveBeenCalled();
  });
});
```

### Integration Tests

```typescript
// API endpoint testing
describe("Products API", () => {
  let app: Hono;

  beforeEach(() => {
    app = new Hono();
    app.route("/api", productsRoutes);
  });

  it("GET /api/products should return products", async () => {
    const res = await app.request("/api/products");
    expect(res.status).toBe(200);

    const data = await res.json();
    expect(data).toHaveProperty("products");
    expect(data).toHaveProperty("total");
  });
});
```

## 📊 Monitoring & Logging

### Logging Configuration

```typescript
import { logger } from "hono/logger";

const app = new Hono();

// Request logging
app.use("*", logger());

// Custom logging middleware
app.use("*", async (c, next) => {
  const start = Date.now();
  await next();
  const ms = Date.now() - start;

  console.log(`${c.req.method} ${c.req.url} - ${ms}ms`);
});
```

### Health Checks

```typescript
app.get("/health", async (c) => {
  const health = {
    status: "healthy",
    timestamp: new Date().toISOString(),
    services: {
      database: await checkDatabaseConnection(),
      redis: await checkRedisConnection(),
      external_apis: await checkExternalAPIs(),
    },
  };

  return c.json(health);
});
```

## 🚀 Deployment

### Environment Configuration

```bash
# .env
DATABASE_URL=postgresql://user:password@localhost:5432/petfood_db
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-key
API_PORT=3000
NODE_ENV=production
```

### Docker Configuration

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

### Railway Deployment

```yaml
# railway.json
{
  "build": { "builder": "NIXPACKS" },
  "deploy": { "startCommand": "npm start", "healthcheckPath": "/health" },
}
```

## 📈 Performance Metrics

### Key Performance Indicators

- **Response Time**: < 200ms for simple queries
- **Throughput**: 1000+ requests per second
- **Database Query Time**: < 50ms average
- **Cache Hit Rate**: > 80%
- **Error Rate**: < 0.1%

### Monitoring Tools

- **Application Performance**: New Relic or DataDog
- **Database Monitoring**: PostgreSQL monitoring tools
- **Log Aggregation**: ELK Stack or similar
- **Uptime Monitoring**: Pingdom or UptimeRobot

---

_This backend implementation plan provides a robust, scalable foundation for the pet food information website with comprehensive data management and API capabilities._
