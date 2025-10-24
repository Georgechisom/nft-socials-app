# Migration from Starknet to Base Network

## Overview
Migrate the dapp from Starknet network to Base network by updating wallet SDK imports from `@starknet-react/core` to `wagmi`, and changing relevant keywords from 'starknet' to 'Base'.

## Tasks
- [ ] Update imports in all files using `@starknet-react/core` to use `wagmi` instead
- [ ] Change keywords 'starknet' to 'Base' in relevant code (e.g., comments, variable names, strings)
- [ ] Update scaffold config and supported chains to use Base instead of Starknet
- [ ] Ensure wagmi providers are set up in App.tsx
- [ ] Test wallet connections and contract interactions on Base

## Files to Update
1. packages/frontend/src/components/Debug/ContractTest.tsx
2. packages/frontend/src/components/Wallet/WalletSelectionModal.tsx
3. packages/frontend/src/components/Wallet/UnifiedWalletModal.tsx
4. packages/frontend/src/components/Feed/CommunityFeed.tsx
5. packages/frontend/src/components/Swap/BrowseSwaps.tsx
6. packages/frontend/src/components/Profile/ProfileView.tsx
7. packages/frontend/src/components/Layout/ScaffoldStarkAppWithProviders.tsx
8. packages/frontend/src/components/Post/CreatePostModal.tsx
9. packages/frontend/src/components/Notifications/NotificationDropdown.tsx
10. packages/frontend/src/components/Modals/SellModal.tsx
11. packages/frontend/src/components/Marketplace/MarketplaceGrid.tsx
12. packages/frontend/src/hooks/usePostNFT.ts
13. packages/frontend/src/hooks/useAccount.ts
14. packages/frontend/scaffold.config.ts
15. packages/frontend/supportedChains.ts
16. packages/frontend/src/App.tsx (uncomment and update providers if needed)

## Notes
- Use `wagmi` hooks like `useAccount`, `useConnect` instead of Starknet equivalents.
- Update chain configurations to Base (Ethereum L2).
- Remove or update Starknet-specific code.
