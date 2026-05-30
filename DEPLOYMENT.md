import React, { useState, useEffect } from 'react';
import axios from 'axios';
import './App.css';

function App() {
  const [dashboardData, setDashboardData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [activeTab, setActiveTab] = useState('all');
  const [selectedStock, setSelectedStock] = useState(null);
  const [stockNews, setStockNews] = useState([]);
  const [stockDetails, setStockDetails] = useState(null);

  const fetchDashboardData = async () => {
    try {
      setLoading(true);
      const response = await axios.get('/api/dashboard');
      setDashboardData(response.data);
    } catch (error) {
      console.error('Error fetching dashboard data:', error);
    } finally {
      setLoading(false);
    }
  };

  const fetchStockNews = async (symbol) => {
    try {
      const response = await axios.get(`/api/stock/${symbol}/news`);
      setStockNews(response.data.news || []);
    } catch (error) {
      console.error('Error fetching news:', error);
    }
  };

  const fetchStockDetails = async (symbol) => {
    try {
      const response = await axios.get(`/api/stock/${symbol}/details`);
      setStockDetails(response.data);
    } catch (error) {
      console.error('Error fetching stock details:', error);
    }
  };

  const handleStockClick = (stock) => {
    setSelectedStock(stock);
    fetchStockNews(stock.symbol);
    fetchStockDetails(stock.symbol);
  };

  useEffect(() => {
    fetchDashboardData();
    const interval = setInterval(fetchDashboardData, 300000); // Refresh every 5 minutes
    return () => clearInterval(interval);
  }, []);

  if (loading && !dashboardData) {
    return (
      <div className="loading-container">
        <div className="spinner-border text-primary" role="status">
          <span className="visually-hidden">Loading...</span>
        </div>
        <h3 className="mt-3">Loading Dashboard...</h3>
      </div>
    );
  }

  const allStocks = [
    ...dashboardData?.chartink_stocks.map(s => ({...s, source: 'Chartink HVQ/HVY/HVE'})) || [],
    ...dashboardData?.['52_week_high'].map(s => ({...s, source: '52 Week High'})) || [],
    ...dashboardData?.volume_spurt.map(s => ({...s, source: 'Volume Spurt'})) || []
  ];

  const filteredStocks = activeTab === 'all' 
    ? allStocks 
    : allStocks.filter(s => s.source.includes(activeTab));

  const duplicates = dashboardData?.duplicates || {};

  return (
    <div className="app-container">
      <header className="app-header">
        <div className="container">
          <div className="row align-items-center">
            <div className="col-md-8">
              <h1 className="app-title">📈 Daily Stock Ideas Dashboard</h1>
              <p className="app-subtitle">Chartink Screener + NSE 52 Week High + Volume Spurt</p>
            </div>
            <div className="col-md-4 text-end">
              <button className="btn btn-primary me-2" onClick={fetchDashboardData}>
                🔄 Refresh
              </button>
              <span className="text-muted small">
                Last updated: {dashboardData?.timestamp}
              </span>
            </div>
          </div>
        </div>
      </header>

      <main className="container my-4">
        {/* Stats Cards */}
        <div className="row g-3 mb-4">
          <div className="col-md-3">
            <div className="stat-card">
              <h3>{allStocks.length}</h3>
              <p>Total Stocks</p>
            </div>
          </div>
          <div className="col-md-3">
            <div className="stat-card warning">
              <h3>{Object.keys(duplicates).length}</h3>
              <p>Duplicates Found</p>
            </div>
          </div>
          <div className="col-md-3">
            <div className="stat-card success">
              <h3>{dashboardData?.chartink_stocks.length || 0}</h3>
              <p>Chartink Screener</p>
            </div>
          </div>
          <div className="col-md-3">
            <div className="stat-card info">
              <h3>{dashboardData?.['52_week_high'].length || 0}</h3>
              <p>52 Week High</p>
            </div>
          </div>
        </div>

        {/* Duplicates Alert */}
        {Object.keys(duplicates).length > 0 && (
          <div className="alert alert-warning mb-4" role="alert">
            <h5 className="alert-heading">⚠️ Stocks Appearing More Than Once:</h5>
            <div className="duplicates-list">
              {Object.entries(duplicates).map(([symbol, count]) => (
                <span key={symbol} className="badge bg-warning text-dark me-2 mb-2">
                  {symbol}: {count} times
                </span>
              ))}
            </div>
          </div>
        )}

        {/* Tab Navigation */}
        <ul className="nav nav-tabs mb-4">
          <li className="nav-item">
            <button 
              className={`nav-link ${activeTab === 'all' ? 'active' : ''}`}
              onClick={() => setActiveTab('all')}
            >
              All Stocks ({allStocks.length})
            </button>
          </li>
          <li className="nav-item">
            <button 
              className={`nav-link ${activeTab === 'Chartink' ? 'active' : ''}`}
              onClick={() => setActiveTab('Chartink')}
            >
              Chartink HVQ/HVY/HVE ({dashboardData?.chartink_stocks.length || 0})
            </button>
          </li>
          <li className="nav-item">
            <button 
              className={`nav-link ${activeTab === '52 Week' ? 'active' : ''}`}
              onClick={() => setActiveTab('52 Week')}
            >
              52 Week High ({dashboardData?.['52_week_high'].length || 0})
            </button>
          </li>
          <li className="nav-item">
            <button 
              className={`nav-link ${activeTab === 'Volume' ? 'active' : ''}`}
              onClick={() => setActiveTab('Volume')}
            >
              Volume Spurt ({dashboardData?.volume_spurt.length || 0})
            </button>
          </li>
        </ul>

        <div className="row">
          {/* Stock List */}
          <div className="col-lg-8">
            <div className="stock-list-card">
              <h4 className="card-title mb-3">📊 Stock List</h4>
              <div className="stock-list">
                {filteredStocks.map((stock, index) => (
                  <div 
                    key={index} 
                    className={`stock-item ${selectedStock?.symbol === stock.symbol ? 'selected' : ''}`}
                    onClick={() => handleStockClick(stock)}
                  >
                    <div className="stock-info">
                      <span className="stock-symbol">{stock.symbol}</span>
                      <span className="stock-source">{stock.source}</span>
                    </div>
                    <div className="stock-details-preview">
                      {stock.ltp && <span className="stock-price">₹{stock.ltp}</span>}
                      {stock.pct_change && (
                        <span className={`stock-change ${parseFloat(stock.pct_change) >= 0 ? 'positive' : 'negative'}`}>
                          {stock.pct_change}
                        </span>
                      )}
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </div>

          {/* Stock Details Panel */}
          <div className="col-lg-4">
            {selectedStock ? (
              <div className="stock-details-card">
                <h4 className="card-title mb-3">📋 {selectedStock.symbol} Details</h4>

                {stockDetails && (
                  <div className="stock-info-section mb-4">
                    <h5>Price Information</h5>
                    <table className="table table-sm table-borderless">
                      <tbody>
                        <tr>
                          <td>Current Price:</td>
                          <td className="text-end fw-bold">₹{stockDetails.current_price?.toFixed(2) || '-'}</td>
                        </tr>
                        <tr>
                          <td>Previous Close:</td>
                          <td className="text-end">₹{stockDetails.previous_close?.toFixed(2) || '-'}</td>
                        </tr>
                        <tr>
                          <td>Day High:</td>
                          <td className="text-end">₹{stockDetails.day_high?.toFixed(2) || '-'}</td>
                        </tr>
                        <tr>
                          <td>Day Low:</td>
                          <td className="text-end">₹{stockDetails.day_low?.toFixed(2) || '-'}</td>
                        </tr>
                        <tr>
                          <td>52W High:</td>
                          <td className="text-end">₹{stockDetails['52_week_high']?.toFixed(2) || '-'}</td>
                        </tr>
                        <tr>
                          <td>52W Low:</td>
                          <td className="text-end">₹{stockDetails['52_week_low']?.toFixed(2) || '-'}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                )}

                <div className="news-section">
                  <h5 className="mb-3">📰 Latest News</h5>
                  {stockNews.length > 0 ? (
                    <div className="news-list">
                      {stockNews.map((news, idx) => (
                        <div key={idx} className="news-item mb-3">
                          <a href={news.link} target="_blank" rel="noopener noreferrer" className="news-title">
                            {news.title}
                          </a>
                          <div className="news-meta small text-muted">
                            {news.publisher} • {news.publish_time}
                          </div>
                        </div>
                      ))}
                    </div>
                  ) : (
                    <p className="text-muted">No news available</p>
                  )}
                </div>
              </div>
            ) : (
              <div className="stock-details-card">
                <p className="text-muted text-center py-5">
                  Click on a stock to view details and news
                </p>
              </div>
            )}
          </div>
        </div>
      </main>

      <footer className="app-footer mt-5">
        <div className="container text-center text-muted">
          <p className="mb-1">Daily Stock Dashboard • Stock Ideas Scanner</p>
          <small>Data sources: Chartink, NSE India, Yahoo Finance</small>
        </div>
      </footer>
    </div>
  );
}

export default App;
