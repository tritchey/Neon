# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

**Building and Testing:**
```bash
# Build the project
swift build

# Run tests
swift test

# Run specific tests
swift test --filter NeonTests
swift test --filter RangeStateTests  
swift test --filter TreeSitterClientTests

# Build for release
swift build -c release
```

**Xcode Project:**
The example project is located in `Projects/NeonExample.xcodeproj` and can be opened in Xcode to test macOS/iOS integration.

## Architecture Overview

Neon is a three-module Swift library for content-based text styling with tree-sitter integration:

### Core Modules

1. **RangeState** (`Sources/RangeState/`) - Low-level hybrid sync/async range processing
   - `RangeProcessor`: On-demand processing of range-based content with lazy evaluation
   - `RangeValidator`: Core building block for range-based content validation
   - `ThreePhaseRangeValidator`: Manages primary, fallback, and secondary data sources
   - `HybridSyncAsyncValueProvider`: Fundamental type for hybrid execution patterns

2. **TreeSitterClient** (`Sources/TreeSitterClient/`) - Tree-sitter integration layer
   - `TreeSitterClient`: Main interface providing UTF-16 compatible API for tree-sitter
   - `BackgroundingLanguageLayerTree`: Manages nested language resolution
   - Supports both sync and async processing to handle large documents efficiently

3. **Neon** (`Sources/Neon/`) - Text system integration and styling management
   - `TextSystemInterface`: Protocol abstracting text system operations
   - `TextViewHighlighter`: Simple NSTextView/UITextView integration
   - `ThreePhaseTextSystemStyler`: True three-phase styling with primary/fallback/secondary sources
   - `TextSystemStyler`: Single-phase style manager

### Key Architectural Patterns

**Hybrid Sync/Async Processing:**
- Small documents process synchronously for low latency
- Large documents automatically switch to async processing
- `RangeFillMode` controls processing behavior (.none, .optional, .required)

**Three-Phase Highlighting:**
1. **Fallback**: Fast pattern-matching for immediate response
2. **Primary**: Tree-sitter parsing for quality syntax highlighting  
3. **Secondary**: Language Server Protocol semantic tokens for enhanced highlighting

**Version-Aware Content:**
- All components support versioned content for efficient invalidation
- `processedUpperBound` tracks what content has been processed
- Content changes trigger minimal recalculation through delta tracking

**Text System Agnostic:**
- Core library doesn't depend on specific text systems (TextKit 1/2, UITextView)
- Integration points provided for common AppKit/UIKit text systems
- Custom text systems can implement `TextSystemInterface`

## Important Implementation Details

**Tree-sitter Integration:**
- Uses UTF-16 code points for NSString compatibility
- Supports nested language injection through tree-sitter's system
- Background processing scales to large documents
- Query results resolved with user-provided text providers

**Performance Considerations:**
- Priority range calculations (visible content) are critical for performance
- TextKit integration requires precise timing control for flicker-free highlighting
- `RangeInvalidationBuffer` manages optimal invalidation timing
- Delta range processing (128..<Int.max) balances responsiveness vs efficiency

**TextKit Challenges:**
- TextKit 1 requires `TSYTextStorage` subclass from TextStory for optimal integration
- TextKit 2 integration has limitations and may not achieve flicker-free highlighting
- Proper invalidation timing is crucial for performance

## Testing Structure

- **NeonTests/**: Core Neon library tests
- **RangeStateTests/**: Range processing and validation tests  
- **TreeSitterClientTests/**: Tree-sitter integration and stress tests
- Uses `NeonTestsTreeSitterSwift` target for testing with Swift parser