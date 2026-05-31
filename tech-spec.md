# FarmConnect — Technical Specification

## Dependencies

| Package | Purpose |
|---------|---------|
| react | UI framework |
| react-dom | React DOM renderer |
| typescript | Type safety |
| vite | Build tool |
| @vitejs/plugin-react | Vite React plugin |
| @tailwindcss/vite | Tailwind CSS v4 Vite plugin |
| tailwindcss | Utility-first CSS |
| lucide-react | Icon library |
| framer-motion | Animations (modal, drawer, transitions) |

## File Structure

```
src/
  main.tsx              — Entry point
  App.tsx               — Root shell: header, sidebar, main content area, modals, toasts
  index.css             — Tailwind imports, theme, animations
  types.ts              — All TypeScript interfaces
  store.ts              — Centralized in-memory state + actions
  data.ts               — Seeded mock data
  components/
    Header.tsx           — App header with logo, role switcher, notifications
    Sidebar.tsx          — Left navigation sidebar
    RoleSwitcher.tsx     — Segmented role toggle
    StatCard.tsx         — Dashboard stat card with count-up
    ProductCard.tsx      — Product grid card with badges
    AuctionCard.tsx      — Auction card with bid input
    OrderCard.tsx        — Order card with timeline
    OrderTimeline.tsx    — Visual status timeline
    MessageList.tsx      — Conversation list panel
    ChatPanel.tsx        — Chat detail panel
    CommunityPostCard.tsx — Community feed card
    Badge.tsx            — Reusable status/role badges
    EmptyState.tsx       — Contextual empty state
    Toast.tsx            — Toast notification system
    Modal.tsx            — Reusable modal wrapper
    CartDrawer.tsx       — Slide-out cart
    ProductDetailModal.tsx — Product detail view
    AddListingModal.tsx  — Farmer add produce form
    AuctionDetailModal.tsx — Auction detail + bidding
    QualityReportModal.tsx — Quality report viewer
    CheckoutModal.tsx    — Checkout flow
    ToastContainer.tsx   — Toast positioning + stacking
  sections/
    DashboardSection.tsx — Role-aware dashboard
    ProductsSection.tsx  — Product browsing + management
    OrdersSection.tsx    — Order management (all roles)
    AuctionsSection.tsx  — Auction browsing + management
    MessagesSection.tsx  — Messaging center
    QualitySection.tsx   — Quality reports (all roles)
    CommunitySection.tsx — Community feed
    ProfileSection.tsx   — User profile
```

## State Architecture

Single centralized store using React Context + useReducer pattern.

### Store Design

```typescript
interface AppState {
  currentRole: 'consumer' | 'farmer' | 'retailer' | 'admin';
  currentUser: User;
  currentSection: string;
  users: User[];
  products: Product[];
  orders: Order[];
  auctions: Auction[];
  bids: Bid[];
  qualityReports: QualityReport[];
  conversations: Conversation[];
  communityPosts: CommunityPost[];
  cart: CartItem[];
  notifications: Notification[];
  toasts: Toast[];
  ui: {
    cartOpen: boolean;
    activeModal: string | null;
    modalData: any;
    sidebarOpen: boolean;
  };
}
```

### Key Actions

- `SET_ROLE` — Switch active role
- `SET_SECTION` — Navigate to section
- `ADD_TO_CART` — Add product to cart
- `REMOVE_FROM_CART` — Remove product from cart
- `UPDATE_CART_QTY` — Change cart quantity
- `PLACE_ORDER` — Create order from cart
- `ADD_PRODUCT` — Farmer creates new listing
- `UPDATE_ORDER_STATUS` — Farmer/retailer updates order
- `PLACE_BID` — Retailer places auction bid
- `CREATE_AUCTION` — Farmer creates auction lot
- `APPROVE_QUALITY` — Admin approves quality report
- `SEND_MESSAGE` — Send chat message
- `CREATE_CONVERSATION` — Start new conversation
- `SHOW_TOAST` — Display toast notification
- `DISMISS_TOAST` — Remove toast
- `OPEN_MODAL` / `CLOSE_MODAL` — Modal management
- `TOGGLE_CART` / `SET_CART_OPEN` — Cart drawer
- `ADD_NOTIFICATION` — Add system notification

## Data Flow

1. User action → dispatch action
2. Reducer updates state immutably
3. Components re-render with new state
4. Cross-role effects built into reducers (e.g., place order → adds order + creates notification + adds system message)

## Role-Based Rendering Strategy

Each section component receives the current role and renders role-appropriate content:
- Uses switch statement or conditional rendering
- Same navigation, different content
- Shared components used across roles where appropriate

## Animation Strategy

| Interaction | Library | Implementation |
|-------------|---------|----------------|
| Modal open/close | framer-motion | AnimatePresence + motion.div with opacity + translateY |
| Cart drawer | framer-motion | AnimatePresence + motion.div with translateX |
| Toast slide-in | CSS keyframes | slideInRight class toggle |
| Role switch content | CSS keyframes | fadeOut → fadeIn with 150ms/250ms |
| Card hover | CSS transitions | translateY + shadow transitions |
| Page load stagger | CSS + IntersectionObserver | Staggered animation-delay |
| Count-up stats | Custom hook | useCountUp with requestAnimationFrame |
| Sidebar mobile | framer-motion | AnimatePresence + width/opacity |

## Key Implementation Notes

1. **Shared state**: All actions operate on the same state object. No separate stores per role.
2. **Mock data**: Pre-seeded with realistic Karnataka data. All IDs are strings.
3. **Role switcher**: Uses a 4-segment control in the header. Instant switch, no page reload.
4. **Cart**: Global cart drawer accessible from header. Cart contents persist across role switches.
5. **Orders**: Single orders array with role filtering. Status updates from farmer flow to consumer.
6. **Auctions**: Bids update auction.currentBid immediately. Bid history tracked separately.
7. **Quality reports**: Admin approval → product.qualityVerified = true → badge appears.
8. **Messages**: Conversations shared. System messages auto-generated on order status changes.
9. **Responsive**: Desktop sidebar → mobile hamburger + bottom nav. Role switcher remains accessible.
10. **Demo flow**: The app is designed around the 16-step demo story. Each step must work end-to-end.
